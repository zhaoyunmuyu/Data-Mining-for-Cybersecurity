# CoPaw 增加“本地上传 skill 文件夹”功能实现方案

> 目标：在 CoPaw 的 Web 端增加一个“上传本地 skill 文件夹（zip）”入口，服务端完成解压、校验并安装到本地 `skills/` 目录。

## 1. 功能边界

- 前端：新增上传按钮，仅接受 `.zip`。
- 后端：新增 `POST /api/skills/upload` 接口。
- 服务层：
  - 临时保存上传包；
  - 解压到临时目录；
  - 校验 `SKILL.md` 是否存在；
  - 防止 Zip Slip（`../` 路径穿越）；
  - 将合法 skill 拷贝到目标目录；
  - 返回 skill 名称、版本（可选）和安装结果。

## 2. 推荐实现步骤

### Step A：前端上传入口

1. 在 skill 列表页增加 `Upload Skill` 按钮。
2. 用 `input[type=file]` 或组件库 Upload，限制：
   - `accept=.zip`
   - `maxCount=1`
3. 上传完成后：
   - 成功：刷新 skill 列表 + toast；
   - 失败：展示后端返回的具体错误（缺少 `SKILL.md`、非法目录等）。

### Step B：后端 API

新增接口（示例）：

```http
POST /api/skills/upload
Content-Type: multipart/form-data
file=<skill.zip>
```

返回：

```json
{
  "ok": true,
  "skill": {
    "name": "example-skill",
    "installed_path": ".../skills/example-skill"
  }
}
```

### Step C：解压与安全校验

核心校验建议：

1. 文件类型：必须 `.zip`。
2. 大小限制：如 20MB。
3. 路径穿越防护：解压前检查每个 entry 的规范化路径必须位于临时目录内。
4. 内容校验：
   - 根目录（或单层子目录）必须包含 `SKILL.md`；
   - 可选：校验 `SKILL.md` 里字段（name、description）。
5. 同名冲突：
   - 可选策略 A：覆盖安装（需 `force=true`）；
   - 可选策略 B：拒绝并提示已存在。

### Step D：安装落盘

1. 目标目录：`$CODEX_HOME/skills/<skill-name>`。
2. 用“先写临时目录再原子替换”避免半安装状态。
3. 安装后刷新 skill 索引（如果 CoPaw 有缓存层，需触发 reload）。

## 3. Python/FastAPI 参考伪代码

```python
@router.post('/api/skills/upload')
async def upload_skill(file: UploadFile):
    assert file.filename.endswith('.zip')

    zip_path = save_temp_file(file)
    workdir = tempfile.mkdtemp(prefix='skill_upload_')

    with zipfile.ZipFile(zip_path) as zf:
        for member in zf.infolist():
            target = (Path(workdir) / member.filename).resolve()
            if not str(target).startswith(str(Path(workdir).resolve())):
                raise HTTPException(400, 'invalid zip path')
        zf.extractall(workdir)

    root = detect_skill_root(workdir)
    if not (root / 'SKILL.md').exists():
        raise HTTPException(400, 'SKILL.md not found')

    skill_name = root.name
    final_dir = Path(os.getenv('CODEX_HOME', '~/.codex')).expanduser() / 'skills' / skill_name
    atomic_replace(root, final_dir)

    return {'ok': True, 'skill': {'name': skill_name, 'installed_path': str(final_dir)}}
```

## 4. Node/Express 参考伪代码

```ts
app.post('/api/skills/upload', upload.single('file'), async (req, res) => {
  if (!req.file?.originalname.endsWith('.zip')) {
    return res.status(400).json({ ok: false, message: 'zip only' })
  }

  const workdir = await fs.mkdtemp(path.join(os.tmpdir(), 'skill_upload_'))
  await unzipWithTraversalCheck(req.file.path, workdir)

  const root = await detectSkillRoot(workdir)
  if (!await exists(path.join(root, 'SKILL.md'))) {
    return res.status(400).json({ ok: false, message: 'SKILL.md not found' })
  }

  const skillName = path.basename(root)
  const finalDir = path.join(process.env.CODEX_HOME ?? '~/.codex', 'skills', skillName)
  await atomicReplace(root, finalDir)

  res.json({ ok: true, skill: { name: skillName, installed_path: finalDir } })
})
```

## 5. 测试清单

1. 正常上传合法 zip（含 `SKILL.md`）=> 成功。
2. zip 内含 `../evil` => 被拒绝。
3. 缺失 `SKILL.md` => 被拒绝。
4. 重复 skill 名称 => 按策略覆盖或拒绝。
5. 超大文件 => 被拒绝。
6. 上传后 skill 列表可见且可执行。

## 6. 兼容性建议

- 若你要支持“直接上传文件夹（非 zip）”，浏览器通常会用 `webkitdirectory`，但跨浏览器兼容性不稳定，建议首版只支持 zip。
- 生产环境建议增加病毒扫描（ClamAV 或云安全服务）。

## 7. 最小可交付版本（MVP）

- [ ] 前端上传 zip 按钮
- [ ] `/api/skills/upload`
- [ ] `SKILL.md` 校验 + Zip Slip 防护
- [ ] 安装到 `skills/`
- [ ] 上传后刷新列表

