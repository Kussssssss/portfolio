# Nguyên Lâm — Portfolio

Static site. Không cần build step.

## Cấu trúc
```
index.html      trang chính
support.js      runtime
image-slot.js   component ảnh
uploads/        ảnh + CV PDF
```

## Chạy local
```bash
npx serve .
```

## Push lên GitHub
```bash
cd C:\Users\Admin\Workspace\portfolio
git init
git add .
git commit -m "portfolio site"
git branch -M main
git remote add origin https://github.com/Kussssssss/portfolio.git
git push -u origin main --force
```

## Deploy Cloudflare Pages
Dashboard → Workers & Pages → Create → Pages → Connect to Git → chọn repo `portfolio`

- Framework preset: **None**
- Build command: *(để trống)*
- Build output directory: `/`

Sau khi deploy: Custom domains → thêm domain.
