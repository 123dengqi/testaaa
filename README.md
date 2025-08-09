# 社区老年健康多模态监测与应急响应系统 - 原型图

这是一个完整的原型图展示系统，包含三类用户界面：
- 社区独居老人（适老化设计）
- 家属（远程监护）
- 社区医护人员（应急响应）

## 部署到 Vercel

### 方法一：通过 GitHub （推荐）

1. 将这个项目推送到 GitHub 仓库
2. 访问 [Vercel.com](https://vercel.com)
3. 使用 GitHub 账号登录
4. 点击 "New Project"
5. 选择您的 GitHub 仓库
6. 点击 "Deploy"

### 方法二：直接上传

1. 访问 [Vercel.com](https://vercel.com)
2. 登录您的账号
3. 点击 "New Project"
4. 选择 "Browse All" 
5. 将整个项目文件夹拖拽到页面上
6. 点击 "Deploy"

### 方法三：使用 Vercel CLI

```bash
# 安装 Vercel CLI
npm i -g vercel

# 在项目目录下运行
vercel

# 按照提示完成部署
```

## 文件结构

```
├── index.html          # 原型图主文件
├── package.json        # 项目配置
├── vercel.json         # Vercel 部署配置
└── README.md          # 说明文档
```

## 功能特色

- ✅ 完整的用户登录注册流程
- ✅ 适老化界面设计（大字体、简化操作）
- ✅ 紧急呼救功能突出显示
- ✅ 多模态健康数据展示
- ✅ 家属远程监护界面
- ✅ 医护端应急响应系统
- ✅ 档案管理和数据统计

## 访问地址

部署完成后，Vercel 会提供一个类似 `https://your-project-name.vercel.app` 的访问地址。
