# AXM Streaming Panel

The complete project bundle is stored in `.axm-package.zip.b64` as Base64-encoded ZIP data.

## Restore the project files

1. Download `.axm-package.zip.b64` from this repository.
2. Decode it to `axm-package.zip` using a Base64 decoder (or Python: `import base64; base64.b64decode(open('.axm-package.zip.b64','rb').read())` and write the result to `axm-package.zip`).
3. Extract the ZIP. It contains `package.json`, `server.js`, `.env.example`, `README.md`, and `public/index.html` inside the `AXM_Streaming_Panel/` folder.
4. Deploy the extracted project to a Node.js host with persistent storage. GitHub Pages cannot run this backend.

Before deployment, set a strong `SESSION_SECRET`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` as hosting environment variables. Do not commit a real `.env` file or passwords.

Only stream media you own or are licensed to distribute. The included catalog entries are demo samples, not a licensed movie library.