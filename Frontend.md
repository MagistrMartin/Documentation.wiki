There are three independent front-end applications: 
- Eshop
- Administration
- Erecept 

All of them use the same backend/API and are single-page applications written using Typescript with [React](https://react.dev/).

# Administration

This page can be accessed only by users with administration rights. It serves to get all the information about the orders and the current state of the web and to set up everything about products, categories and the whole web. 

This page is available under the following link: [https://admin.magistrmartin.cz/](https://admin.magistrmartin.cz/)

# Eshop

This page is the eshop that is available to customers. It has four different mutations: 
- MagistrMartin
- MagistrMarek
- MagistrAdam
- MagistrPatrik

All the mutations are the same pages on different domains, but they differ mostly by some labels and names. Some of the mutations also use different prices and discounts. All the differences between mutations are managed using environment files.

The mutations are available under the following links:

- [https://magistrmartin.cz/](https://magistrmartin.cz/) - Primary e-shop found at
- [https://magistrmarek.cz/](https://magistrmarek.cz/)  - Heureka variant with different prices and discounts
- [https://magistradam.cz/](https://magistradam.cz/) - Not used yet
- [https://magistrpatrik.cz/](https://magistrpatrik.cz/) - Not used yet

## Erecept

This is a separate site serving to reserve electronic prescriptions. 

It is available under the following link: [https://erecept.magistrmartin.cz/](https://erecept.magistrmartin.cz/)

# Common package

Some features and utils are shared across all the frontend applications. These utils are defined in [common package](https://github.com/MagistrMartin/eshop-frontend-shared), which is automatically installed in each frontend application.

# How to run

All the pages are automatically published to the server, and in the case of e-shop to all mutations, after each commit or merge to the master branch.

To run the service locally, you need to install and set up a [Node Package Manager (npm)](https://nodejs.org/en/learn/getting-started/an-introduction-to-the-npm-package-manager). 

Before first start, you also need to authenticate with to the package registry with the following command

```sh
npm login --scope=@magistrmartin --auth-type=legacy --registry=https://npm.pkg.github.com
```

For authentication use your GitHub login with npm registry authentication token (can be generated in GitHub) as a password.
In GitHub you can find token generation in `Settings -> Developer settings -> Personal access tokens -> Tokens(classic)`.

Then, you need to use the following commands to start the application.

```sh
npm install
npm start
```

You need to run the `npm install` only before the first run, and then you can only use the `npm start` command. The webpage is afterwards accessible in your browser via the link `http://localhost:3000`.

The e-shop is, by default, run as a MagistrMartin mutation. To start a different mutation, you can use one of the following commands.

```sh
npm run start:marek
npm run start:adam
npm run start:patrik
```

:warning: ***Even if the frontend is run locally it connects to the production API and hence production databases.***

>  TODO - run and connect front-end to the locally started backend

## Development with VS Code

For development in VS Code [JavaScript and TypeScript Nightly](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-typescript-next) extensions are recommended along with [Prettier Fromater](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

## Formatting

The code is formatted using Prettier using a predefined formatting configuration in the repositories. Please install Prettier and follow the defined formatting rules.