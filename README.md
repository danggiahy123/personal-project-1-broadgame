# BroadGame - React Native Expo App

Ứng dụng game được xây dựng bằng React Native và Expo.

## Cài đặt

### Yêu cầu hệ thống
- Node.js (phiên bản 16 trở lên)
- npm hoặc yarn
- Expo CLI
- Expo Go app trên điện thoại (iOS/Android)

### Cài đặt dependencies

```bash
npm install
```

hoặc

```bash
yarn install
```

### Cài đặt Expo CLI (nếu chưa có)

```bash
npm install -g @expo/cli
```

## Chạy ứng dụng

### Khởi động development server

```bash
npm start
```

hoặc

```bash
expo start
```

### Chạy trên thiết bị cụ thể

- **Android**: `npm run android` hoặc `expo start --android`
- **iOS**: `npm run ios` hoặc `expo start --ios`
- **Web**: `npm run web` hoặc `expo start --web`

### Chạy trên thiết bị thật

1. Cài đặt Expo Go app trên điện thoại
2. Quét QR code hiển thị trong terminal
3. Ứng dụng sẽ load trên thiết bị của bạn

## Cấu trúc dự án

```
├── App.js                 # Component chính của ứng dụng
├── app.json              # Cấu hình Expo
├── package.json          # Dependencies và scripts
├── babel.config.js       # Cấu hình Babel
├── metro.config.js       # Cấu hình Metro bundler
├── .gitignore           # Git ignore rules
└── README.md            # Hướng dẫn này
```

## Tính năng hiện tại

- ✅ Navigation giữa các màn hình
- ✅ Màn hình Home với giao diện đẹp
- ✅ Màn hình Game (placeholder)
- ✅ Màn hình Settings (placeholder)
- ✅ Responsive design
- ✅ Safe area handling

## Phát triển tiếp

Để phát triển thêm ứng dụng, bạn có thể:

1. Thêm các component mới trong thư mục `components/`
2. Thêm các màn hình mới trong `screens/`
3. Thêm navigation routes trong `App.js`
4. Cài đặt thêm packages cần thiết

## Troubleshooting

### Lỗi Metro bundler
```bash
npx expo start --clear
```

### Reset cache
```bash
npm start -- --reset-cache
```

### Cài đặt lại dependencies
```bash
rm -rf node_modules
npm install
```

## Liên hệ

Nếu có vấn đề gì, hãy tạo issue hoặc liên hệ với team phát triển.
