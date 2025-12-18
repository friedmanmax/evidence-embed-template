# Welcome to Promise's fork of evidence.dev

evidence.dev allows us to spin up static sites.

## To start a new site:

1. From the root, run:
   ```sh
   npx degit evidence-dev/template project-name
   ```
2. Change into your new project folder:
   ```sh
   cd project-name
   ```
3. Install dependencies:
   ```sh
   npm install
   ```
4. To compile sources:
   ```sh
   npm run sources
   ```
5. For hotloading development:
   ```sh
   npm run dev
   ```
6. To generate a static bundle:
   ```sh
   npm run build
   ```

This will create a static bundle in the `build` folder, which can be served from the index of a server. References in the `index.html` file are relative, so it must be served from the root of a server or subdomain.
