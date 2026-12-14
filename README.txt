瓦特 WEB V1.0 第一轮认证测试版
1. GitHub 新建公开仓库 ai-watt-web，上传 index.html、style.css、app.js、.nojekyll 到根目录。
2. Settings > Pages > Deploy from a branch > main / (root) > Save。
3. Cloudflare dwatt-auth 设置 > 运行时变量和密钥，新增普通文本变量 ALLOWED_ORIGIN，值为 Pages 网站来源，例如 https://shishishare.github.io （不含仓库路径和末尾斜杠，实际以你的 Pages 地址为准）。部署。保留 DB 和 ADMIN_PASSWORD。
4. 打开 Pages 地址，测试正式账号、体验账号、退出、两个浏览器同一正式账号登录（旧会话最多约30秒后检查，后台标签可能延迟）。管理员后台仍使用原 /admin 地址。
5. 此版不生产视频、不扣次数、不上传素材。仅认证、权限显示、五模块导航、主题、环境检测。会话仅内存保存，刷新需重新登录。浏览器设备标识保存在 localStorage，可被清除。纯前端不能防止修改客户端代码。
