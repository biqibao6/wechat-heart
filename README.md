# 微信爱心网页

这是一个由 Python Flask 提供的手机网页。好友在微信中打开链接后，会先看到“我想你了”的弹窗；点击按钮后，会出现跳动的爱心。

## 在电脑上预览

需要先安装 Python 3，然后在项目目录运行：

```powershell
python -m pip install -r requirements.txt
python app.py
```

浏览器打开 `http://127.0.0.1:5000` 即可预览。

## 变成可发送的链接

本项目可部署到支持 Python 的云平台，例如 Render：

1. 将整个项目上传到 GitHub 仓库。
2. 在 Render 新建 Web Service 并连接该仓库。
3. Build Command 填写 `pip install -r requirements.txt`。
4. Start Command 填写 `gunicorn app:app`。
5. 部署完成后，平台会生成一个 `https://...` 公网链接。
6. 把该链接发送到微信，好友即可直接打开。

微信中的外部链接可能显示安全提示，这是微信自身的安全机制。正式长期使用时，建议采用已备案域名和中国大陆服务器。
