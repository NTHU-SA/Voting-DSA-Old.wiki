Welcome to the Voting-DSA wiki!


***

# 參考 TODO

- [ ] OAuth
    - [ ] [申請單](https://oauth.ccxp.nthu.edu.tw/v1.1/doc/)
        - [ ] 網域確認
        - [ ] 技術負責人確認
        - [ ] 資料範圍確認
        - [ ] 註冊組審核
        - [ ] 課外組審核
        - [ ] 計中審核
- [ ] 選舉資料
    - [ ] 公布選舉資訊
    - [ ] 確認參選人資料無誤
        - [ ] 基本資料、政見
        - [ ] 照片上傳 imgur
- [ ] 投票系統
    - [ ] 資料匯入
    - [ ] 系統搭建
    - [ ] 內部測試
    - [ ] 排成投票時間

# 部署

# 測試

切換測試用 `.env`

```
cp .env.dev .env
```

## 進階功能
- （選用） 啟用內建的 Stub 驗證，即可模擬成任何學號（**注意，網域可能得更改，並且確認是否有用 HTTPS**）
```
OAUTH_AUTHORIZE=http://127.0.0.1:3000/mock/auth
OAUTH_TOKEN_URL=http://127.0.0.1:3000/mock/token
OAUTH_RESOURCE_URL=http://127.0.0.1:3000/mock/resource
OAUTH_LOGIN=http://127.0.0.1:3000/mock/auth
```
***
