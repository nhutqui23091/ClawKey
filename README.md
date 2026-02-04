

⸻


<details>
<summary><strong>📄 README.md (bấm mở ra để copy toàn bộ)</strong></summary>


# OpenClaw AI Agent – Full Setup Guide (Telegram + OpenAI + ClawKey)

Hướng dẫn từ đầu tới cuối để tạo một AI Agent chạy 24/7 bằng OpenClaw, chat qua Telegram, dùng OpenAI, và (tuỳ chọn) xác minh human ownership bằng ClawKey / VeryAI palm scan.

---

## Mục tiêu
- AI Agent dùng OpenAI
- Chat Telegram
- (Tuỳ chọn) Verify bằng VeryAI
- Chạy nền 24/7

---

## A. Cài Node.js
1. https://nodejs.org → tải LTS
2. Cài đặt
3. Kiểm tra:
```powershell
node -v
npm -v


⸻

B. Lấy API

OpenAI
	•	https://platform.openai.com/api-keys
	•	Create key → copy sk-...

Telegram
	•	Telegram → @BotFather
	•	/newbot
	•	Copy Bot Token

⸻

C. Cài OpenClaw

npm install -g openclaw@latest


⸻

D. Onboard (NHẬP API)

openclaw onboard

	•	Provider: OpenAI
	•	API Key: dán sk-...
	•	Platform: Telegram
	•	Bot Token: dán token

⸻

E. Test

openclaw status

Telegram → nhắn hello

⸻

F. Identity

OpenClaw tự tạo:

~/.openclaw/identity/device.json


⸻

G. (Tuỳ chọn) ClawKey / VeryAI

Tạo challenge

node clawkey-register.js

Register

curl.exe -X POST https://api.clawkey.ai/v1/agent/register/init `
 -H "Content-Type: application/json" `
 --data-binary "@challenge.json"

Mở registrationUrl → palm scan

⸻

H. Chạy nền

openclaw daemon install
openclaw daemon start


⸻

I. Gỡ sạch

openclaw daemon uninstall
npm uninstall -g openclaw
Remove-Item -Recurse -Force "$env:USERPROFILE\.openclaw"


⸻

License

MIT

</details>

---

## KẾT LUẬN
- README **đầy đủ**, không thiếu
- GitHub đôi khi **chưa render hết**
- Cứ **Commit xong rồi xem lại** là thấy toàn bộ

Nếu bạn muốn, mình có thể:
- ✨ Chia README thành **Beginner / Advanced**
- 🌍 Viết **bản tiếng Anh**
- 🔐 Thêm **Security notes** cho public repo
- 🚀 Tối ưu README để **người khác copy làm không lỗi**

Bạn muốn README theo hướng **public** hay **chỉ dùng cá nhân**?