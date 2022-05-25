# Dev

## Service Worker

### API

- MDN: https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API

- Google Web Fundamentals: https://developers.google.com/web/fundamentals/primers/service-workers

### option

options for navigator.serviceWorker.register are desribed in 

- 'none' : https://developers.google.com/web/updates/2019/09/fresher-sw

### updating

- [Handling Service Worker updates – how to keep the app updated and stay sane](https://whatwebcando.today/articles/handling-service-worker-updates/)

## Test

### Cypress

#### tips

- cypress/index.js
 
```json
{
	"type": "commonjs"
}
```

#### eslint

- use [plugin](https://github.com/cypress-io/eslint-plugin-cypress)

- add lines to eslint.json

```
  "env": {
    "cypress/globals": true
  },
```

```
  "plugins": [
    "cypress"
  ]
```

```

#### settings

- [cypress.json](https://docs.cypress.io/guides/references/configuration#cypress-json)
