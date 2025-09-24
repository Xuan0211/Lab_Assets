## Lab Assets Management

Lab Assets Management is a web application designed to help laboratories efficiently manage their assets, including equipment, borrowing, returning, registration, and transfers. Built with Vue.js and UniApp, it provides a modern, user-friendly interface for asset tracking and administration.

---

### Features

- **Asset Management:** Add, view, and update asset details.
- **Borrow & Return:** Track asset borrowing and returning processes.
- **Registration:** Register new assets into the system.
- **Transfer:** Manage asset transfers between locations or users.
- **Overview Dashboard:** Get a summary of asset status and activities.
- **Admin Panel:** Manage users and administrative settings.
- **Responsive UI:** Works across desktop and mobile devices.

---

### Project Structure

```
Lab_Assets/
├── App.vue                # Main Vue app entry
├── main.js                # App bootstrap
├── index.html             # HTML entry point
├── common.css, uni.scss   # Global styles
├── manifest.json          # App manifest
├── pages.json             # UniApp pages config
├── pages/                 # Main app pages
│   ├── admin/             # User management
│   ├── assets/            # Asset add, detail, list
│   ├── borrow/            # Borrowing assets
│   ├── return/            # Returning assets
│   ├── register/          # Asset registration
│   ├── transfer/          # Asset transfer
│   ├── overview/          # Dashboard/overview
│   └── index/             # Home page
├── static/                # Static assets (e.g., logo)
├── uni_modules/           # UniApp modules/components
├── uniCloud-aliyun/       # Cloud functions & database
└── ...
```

---

### Getting Started

1. **Install Dependencies**
	```bash
	npm install
	```

2. **Run the Project**
	```bash
	npm run dev
	```

3. **Build for Production**
	```bash
	npm run build
	```

---

### Tech Stack

- [Vue.js](https://vuejs.org/)
- [UniApp](https://uniapp.dcloud.io/)
- [uniCloud](https://uniapp.dcloud.net.cn/uniCloud/)



