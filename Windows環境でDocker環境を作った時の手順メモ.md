# DockerをWindows環境上に構築
## 前提条件
### 必要なミドルウェア
- Windows 11 Home
- Docker Desktop

# 実施
## Dockerをインストールする。
- [Docker Desktopのダウンロードページ](https://docs.docker.com/desktop/install/windows-install/)より、インストーラーをダウンロード。
-  インストーラーを実行する。
-  インストールが完了したらこのような画面が表示されるので、「Close and restart」をクリックする。(PC再起動が走るので注意)
<img width="530" alt="image" src="https://user-images.githubusercontent.com/42519576/211203990-8f80a656-e5e1-4696-8285-9c6f1f066ba6.png">

- Dockerの規約同意ページが表示されるので、「Accept」をクリック。
<img width="605" alt="image" src="https://user-images.githubusercontent.com/42519576/211204337-a7485bb8-d22e-4b64-894b-fdb49688d1b1.png">

- タスクマネージャーを起動して、「Docker Desktop Service」が動いていることを確認する。
<img width="555" alt="image" src="https://user-images.githubusercontent.com/42519576/211204538-4b776fa2-238a-4efd-b0de-0f4facab7647.png">

- ショートカットから「Docker Desktop」を起動する。
<img width="237" alt="image" src="https://user-images.githubusercontent.com/42519576/211204801-c0dca807-f9ed-4147-b204-7e41f7122b79.png">

- WSL2のインストールをするように言われるので、WSL2カーネルを指定の方法でインストールする。インストール後、「Restart」をクリックする(PC再起動が走るので注意)。
<img width="956" alt="image" src="https://user-images.githubusercontent.com/42519576/211204971-c853e0ce-87b9-4eba-b6fd-503107d9a146.png">
