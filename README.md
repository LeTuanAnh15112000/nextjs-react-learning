# Next.js Learning Project 📚

## 📋 Giới thiệu

Dự án học tập Next.js 15 và React 19, được thực hiện theo khóa học [**Next.js Super - Từ cơ bản đến nâng cao**](https://www.youtube.com/watch?v=ucdjfU_XKpw&list=PLFfVmM19UNqn1ZIWvxn1artfz-C6dgAFb) của Dư Thanh Được.

**📝 Lưu ý:** 
- **Backend (API Server):** Được giảng viên cung cấp sẵn
- **Frontend (Client):** Code trong quá trình học tập và thực hành
- Mục đích: Học và thực hành React fundamentals, Next.js App Router

## 🛠️ Tech Stack

**Frontend (Learning Focus):**
- Next.js 15 (App Router)
- React 19 (Components, Hooks, Props)
- TypeScript
- Tailwind CSS + Shadcn/ui
- React Hook Form + Zod

**Backend (Provided):**
- Fastify + Prisma + PostgreSQL

## 📚 Kiến thức React đã áp dụng

### 1. **Components**
- Functional Components với TypeScript
- Server Components và Client Components
- Component composition và reusability
- Custom UI Components (Button, Form, Input, etc.)

```tsx
// Example: Client Component với useState
'use client'
import { useState } from 'react'

export default function ProfileForm() {
  const [isLoading, setIsLoading] = useState(false)
  // ...component logic
}
```

### 2. **State Management**
- `useState` - Local component state
- `useContext` - Global state (Theme, Auth)
- Form state với React Hook Form
- Server state với Server Actions

### 3. **Props**
- Type-safe props với TypeScript interfaces
- Props drilling và component communication
- Children props và component composition

```tsx
// Example: Props typing
interface HeaderProps {
  user?: { name: string; email: string }
  onLogout?: () => void
}

export function Header({ user, onLogout }: HeaderProps) {
  // ...component logic
}
```

### 4. **Hooks**
- `useState`, `useEffect` - Lifecycle management
- `useContext` - Context API
- `useRouter` - Next.js navigation
- Custom hooks (useToast)

## 🎯 Tính năng đã học & thực hành

✅ **Authentication:** Đăng ký, đăng nhập, logout, protected routes  
✅ **User Profile:** Cập nhật thông tin cá nhân  
✅ **Products CRUD:** Thêm, sửa, xóa, xem danh sách sản phẩm  
✅ **News/Blog:** Tích hợp microCMS để hiển thị bài viết  
✅ **UI Components:** Dark/Light theme, Toast notifications, Form validation  

## 📁 Cấu trúc Project

```
├── client/                # Frontend code (học & code theo)
│   └── src/
│       ├── app/          # Next.js App Router
│       ├── components/   # React Components
│       ├── hooks/        # Custom Hooks
│       └── apiRequests/  # API calls
├── server/               # Backend (giảng viên cung cấp)
└── docs/                 # 📝 Ghi chú học tập (learning notes)
```

> 💡 **Xem thêm:** [Ghi chú học tập chi tiết](docs/README.md)

## 🚀 Cài đặt và Chạy

### Client (Frontend)
```bash
cd client
npm install
npm run dev
# Chạy tại: http://localhost:3000
```

### Server (Backend - Provided)
```bash
cd server/source
npm install
npx prisma generate
npx prisma db push
npm run dev
# Chạy tại: http://localhost:4000
```

## 📖 Kiến thức đã học trong khóa

**Next.js:**
- App Router (routing mới của Next.js 15)
- Server Components vs Client Components
- Server Actions
- Middleware (authentication)
- Image optimization

**React Fundamentals:**
- Components, Props, State
- Hooks (useState, useEffect, useContext, custom hooks)
- Form handling với React Hook Form
- TypeScript với React

## 🎓 Kết quả đạt được

Qua khóa học này, tôi đã nắm vững:
- ✅ React fundamentals (Component, State, Props)
- ✅ Next.js App Router architecture
- ✅ TypeScript trong React
- ✅ State management patterns
- ✅ API integration và error handling
- ✅ Authentication flow với JWT

---

**🎥 Course:** [Next.js - Dư Thanh Được](https://www.youtube.com/watch?v=ucdjfU_XKpw&list=PLFfVmM19UNqn1ZIWvxn1artfz-C6dgAFb)  
**📚 Project Type:** Learning & Practice Project