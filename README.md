## XMinds TaskDeck Front

XMinds TaskDeck is an agile project management frontend: backlogs, taskboards,
kanban, issues, wiki, epics and team management in one place.

This project is a white-label build of [Taiga](https://taiga.io/) front and is
distributed under the same AGPL-3.0-or-later license. Original copyright and
attribution notices are kept in [AUTHORS.rst](AUTHORS.rst) and [LICENSE](LICENSE).

## Configuration

Copy `conf/conf.example.json` to `conf/conf.json` and point `api` at your
XMinds TaskDeck backend:

```json
{
    "api": "http://localhost:8000/api/v1/",
    "eventsUrl": null,
    "baseHref": "/",
    "defaultLanguage": "en",
    "themes": ["taiga"],
    "defaultTheme": "taiga"
}
```

The `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` values are
deployment specific and should be set to your own endpoints.

## Initial dev env

Install requirements:

**Node + Gulp**

We recommend using [nvm](https://github.com/creationix/nvm) to manage different node versions.

```
npm start
```

And go in your browser to: http://localhost:9001/

#### E2E test

If you want to run e2e tests

```
npm install -g protractor
npm install -g mocha
npm install -g babel@5

webdriver-manager update
```

To run a local Selenium Server, you will need to have the Java Development Kit (JDK) installed.

## Tests

#### Unit tests

-   To run **unit tests**

    ```
    npx gulp
    ```

    ```
    npm test
    ```

#### E2E tests

-   To run **e2e tests** you need the XMinds TaskDeck backend running and

    ```
    npx gulp
    ```

    ```
    webdriver-manager start
    ```

    ```
    protractor conf.e2e.js --suite=auth     # To tests authentication
    protractor conf.e2e.js --suite=full     # To test all the platform authenticated
    ```

## License

Every code patch accepted in this repository is licensed under [AGPL 3.0](LICENSE).
You must be careful to not include any code that can not be licensed under this
license.

Please read carefully [our license](LICENSE) and ask us if you have any
questions as well as the upstream [Contribution policy](CONTRIBUTING.md).
