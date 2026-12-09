# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

* in github -> Pages (the url)

- [Demo](https://mbulchak.github.io/test/)

## Don't forget It, if you are doing a deploy

* create a personal token 

```js
 avatar image -> settings-> developer settings -> tokens (classics)
```

* and them in you project settup add this key/token
```js
  settings -> secrets and variables -> actions -> repositary keys
```

* in .github/workflows/deploy.yml change


```js
env:
          GITHUB_TOKEN: ${{ secrets.YOUR_SECRET_TITLE }}
```

* in vite config also change the project name
```js
base: '/test/'
```