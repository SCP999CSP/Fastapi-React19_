# React19

## 搭建环境

### 直接搭建

```bash
npm install -g pnpm
```

会生成pnpm.lock.yaml和node_model



### swc-js搭建：

```bash
npm create vite@latest my-react-app -- --template react-swc
```

### swc-ts搭建:

```bash
npm create vite@latest my-jsreact-app -- --template react-swc-ts
no no
******************************************************************
pnpm create vite my-jsreact-app --template react-swc-ts
安装依赖package.json：
pnpm install
启动开发服务器：
pnpm run dev
```



### package.json：

看命令

```json
  "dependencies": {
    "lucide-react": "^0.400.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-router-dom": "^6.22.0",
    "recharts": "^3.0.2"
  },
```

运行依赖

```json
  "devDependencies": {
    "@eslint/js": "^9.39.1",
    "@types/react": "^19.2.2",
    "@types/react-dom": "^19.2.2",
    "@vitejs/plugin-react-swc": "^4.2.1",
    "eslint": "^9.39.1",
    "eslint-plugin-react-hooks": "^7.0.1",
    "eslint-plugin-react-refresh": "^0.4.24",
    "globals": "^16.5.0",
    "vite": "npm:rolldown-vite@7.2.2"
  },
```

### vite.config管理

- **路径别名 (Alias)**

```typescript
import path from 'path'
import { defineConfig } from 'vite'

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@comp': path.resolve(__dirname, './src/components'),
    },
  },
})
```

- 使用server:，例如设置服务器端口

```typescript
import { defineConfig, loadEnv } from 'vite'
server: {
      port: env.VITE_APP_PORT ? Number(env.VITE_APP_PORT) : 5173,
    },
```

port: env.VITE_APP_PORT ? Number(env.VITE_APP_PORT) : 5173,解释port=A？B:C, B数字化env.VITE_APP_PORT（默认3000的字符串）



# FastAPI 

## 搭建环境

### 1 虚拟环境

```shell
pyenv local 3.12 #切换到3.12版本
python --version/python -v
***************************************
1 虚拟环境
python -m venv myvenv   #创建
myvenv\Scripts\activate  #激活
deactivate              #退出
***************************************
2 requirements.txt
pip install -r requirements.txt
pip freeze > requirements.txt
```

### 2 requirements（MySQL）

```
fastapi==0.109.1
uvicorn==0.24.0
PyYAML==6.0.1
loguru==0.7.2  #日志
sqlalchemy>=2.0.25 #orm
aiomysql>=0.2.0  #MySQL异步数据库桥梁
cryptography>=42.0.0 #处理密码
colorama>=0.4.6 #彩色化日志
```

