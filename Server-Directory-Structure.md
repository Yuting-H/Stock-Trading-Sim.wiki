# Directory Structure for this project

[Generator](https://tree.nathanfriend.com/?s=(%27opti8s!(%27fancy!true~fullPath!false~trailingSlash!true~rootDot!false)~5(%275%27Stock-Trading-Sim92node_modules2client0cs7j7index.html*server0util7c8fig0middleware0route7c8troller7service7app.js*docs2.env9ignore434-lock3*README*%3Cfirebase%20admin%20credential%3E3%27)~versi8!%271%27)*%5Cn60262%2F*3.js84*package5source!6%20%207s08on9*.git%01987654320*)

```
Stock-Trading-Sim/
├── .git/
├── node_modules/
├── client/
│   ├── css/
│   ├── js/
│   └── index.html
├── server/
│   ├── utils/
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   └── app.js
├── docs/
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── README
└── <firebase admin credential>.json
```

## Server
- utils: helper functions, like getting dates
- config: set-up functions, like setting up firebase
- middleware: ExpressJS middleware functions
- routes: define and organize routes, maps routes to controllers, each route should export an express router
- controllers: accepts incoming REST request from frontend, call service layer to process data, construct and respond response to frontend
- services: core business logic, interacting with database
- app.js: entry point, import middlewares and global packages , define route collections
