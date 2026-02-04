# ClawKey
QUY TRÌNH TẠO AI AGENT CHẠY 24/7
(OpenClaw + OpenAI + Telegram + ClawKey/VeryAI)

Môi trường: Windows 10 / 11

PHẦN A – CHUẨN BỊ (BẮT BUỘC)
A1. Kiểm tra máy
Windows 10 hoặc 11

Có quyền Administrator

Có Internet

A2. Cài Node.js (nếu chưa có)
Mở Chrome

Vào: https://nodejs.org

Tải LTS version

Cài đặt → Next → Next → Finish

Kiểm tra:

Mở PowerShell

Gõ:

node -v
npm -v
→ Có số version = OK

PHẦN B – LẤY CÁC API (CHỈ LẤY, CHƯA NHẬP)
B1. Lấy OpenAI API Key
Mở Chrome

Vào: https://platform.openai.com

Đăng nhập

Vào mục API Keys

Chọn Create new secret key

Copy key dạng:

sk-xxxxxxxxxxxxxxxx
Dán vào Notepad, lưu lại

⚠️ Không gửi key này cho ai

B2. Tạo Telegram Bot + lấy Token
Mở Telegram

Tìm: @BotFather

Gõ:

/newbot
Đặt:

Tên bot: tuỳ ý

Username: bắt buộc kết thúc bằng _bot

BotFather trả về:

HTTP API Token: 123456789:AAxxxxxx
Copy token

Dán vào Notepad

PHẦN C – CÀI OPENCLAW (TẠO AI AGENT)
C1. Cài OpenClaw
Mở PowerShell (bình thường):

npm install -g openclaw@latest
Kiểm tra:

openclaw --version
PHẦN D – ONBOARD (NHẬP API – CHỖ DUY NHẤT)
⚠️ TẤT CẢ API CHỈ NHẬP Ở BƯỚC NÀY

D1. Chạy wizard
openclaw onboard
D2. Trả lời từng câu hỏi
1️⃣ AI Provider
→ Chọn: OpenAI

2️⃣ Authentication method
→ Chọn: API Key

3️⃣ OpenAI API Key
→ Dán key sk-...
→ Enter

4️⃣ Messaging platform
→ Chọn: Telegram

5️⃣ Telegram Bot Token
→ Dán token BotFather
→ Enter

6️⃣ Các câu hỏi khác
→ Chọn Default / Yes / Enter hết

👉 Kết thúc bước này:

AI agent được tạo

OpenAI đã gắn

Telegram đã gắn

PHẦN E – KIỂM TRA OPENCLAW CHẠY
E1. Kiểm tra trạng thái
openclaw status
Phải thấy Telegram = ON

E2. Test bot
Mở Telegram

Nhắn bot:

hello
👉 Bot trả lời = OK

⛔ Nếu không trả lời
→ DỪNG TẠI ĐÂY, chưa làm bước tiếp theo

PHẦN F – OPENCLAW TẠO IDENTITY (TỰ ĐỘNG)
⚠️ BẠN KHÔNG TẠO – KHÔNG SỬA – CHỈ BIẾT NÓ TỒN TẠI

Sau onboard, OpenClaw tự tạo file:

C:\Users\<TênUser>\.openclaw\identity\device.json
File này chứa:

deviceId

publicKey

privateKey

👉 Đây là ID duy nhất của agent

PHẦN G – (TUỲ CHỌN) VERIFY AGENT BẰNG CLAWKEY / VERYAI
⚠️ BƯỚC NÀY:

KHÔNG BẮT BUỘC

KHÔNG ẢNH HƯỞNG BOT CHẠY

Chỉ dùng khi bạn muốn chứng minh agent do người thật sở hữu

G1. Lấy deviceId
notepad $env:USERPROFILE\.openclaw\identity\device.json
Copy giá trị:

"deviceId": "xxxxxxxx"
G2. Tạo file ký challenge
G2.1. Tạo file JS
notepad clawkey-register.js
Dán TOÀN BỘ đoạn sau:

const crypto = require("crypto");
const fs = require("fs");
const os = require("os");

const identity = JSON.parse(
  fs.readFileSync(`${os.homedir()}/.openclaw/identity/device.json`, "utf8")
);

const message = `clawkey-register-${Date.now()}`;
const privateKey = crypto.createPrivateKey(identity.privateKeyPem);
const signature = crypto.sign(null, Buffer.from(message, "utf8"), privateKey);

const publicKeyDer = crypto
  .createPublicKey(identity.publicKeyPem)
  .export({ type: "spki", format: "der" });

const challenge = {
  deviceId: identity.deviceId,
  publicKey: publicKeyDer.toString("base64"),
  message,
  signature: signature.toString("base64"),
  timestamp: Date.now(),
};

fs.writeFileSync("challenge.json", JSON.stringify(challenge, null, 2));
G2.2. Chạy script
node clawkey-register.js
→ Tạo file:

challenge.json
G3. Gửi challenge lên ClawKey
curl.exe -X POST "https://api.clawkey.ai/v1/agent/register/init" `
  -H "Content-Type: application/json" `
  --data-binary "@challenge.json"
Kết quả trả về:

registrationUrl

sessionId

expiresAt

G4. Palm scan
Copy registrationUrl

Dán vào trình duyệt

Đăng nhập VeryAI

Quét lòng bàn tay

Hoàn thành

G5. Kiểm tra verify
curl.exe https://api.clawkey.ai/v1/agent/verify/device/<DEVICE_ID>
Nếu thấy:

registered: true
verified: true
→ DONE

PHẦN H – CHẠY AGENT 24/7 (KHÔNG MỞ POWERSHELL)
H1. Mở PowerShell Run as Administrator
H2. Cài daemon
openclaw daemon install
H3. Start daemon
openclaw daemon start
H4. Kiểm tra
openclaw daemon status
→ running

👉 Restart máy → bot vẫn chạy

PHẦN I – XOÁ SẠCH NẾU MUỐN RESET
I1. Gỡ daemon
openclaw daemon uninstall
I2. Gỡ OpenClaw
npm uninstall -g openclaw
I3. Xoá dữ liệu
Remove-Item -Recurse -Force "$env:USERPROFILE\.openclaw"
Remove-Item -Force "$env:USERPROFILE\challenge.json"
Remove-Item -Force "$env:USERPROFILE\clawkey-register.js"
I4. Thu hồi API
Xoá OpenAI API key

Xoá Telegram bot

