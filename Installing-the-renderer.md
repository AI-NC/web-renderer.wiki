There are two similar ways of adding the AI-NC package/s to your repository. The first is adding a line to your `.npmrc` file, and the second is adding them with `npm` or `yarn`. The following instructions are for `npm` but `yarn` has analogous methods.

## Using `.npmrc`

`.npmrc` is a good set-and-forget method for using these packages in local development

1. For local development, if you don't already have one, add add a `.npmrc` file at the root level of your project *(same level as the package.json)*. It is good practice to add this file to your `.gitignore`.

2. To your `.npmrc` add:
```
@ai-nc:registry=https://npm.pkg.github.com/ai-nc
```

3. Then packages can be added to you `package.json` as a dependency: 

```
"dependencies": {
    "@ai-nc/renderer-core": "^0.1.0",
    "@ai-nc/renderer-react": "^0.1.0",
    ...
},
```

**OR:** packages can be installed with the command line:

```
npm install @ai-nc/renderer-react
```

## Using `npm`

Directly setting the registry with a package manager is less ergonomic for local development, but is much easier to troubleshoot in a deployment build script.

1. To allow the use of these packages in a build environment add the following command to your preBuild phase (these must be executed before `npm install`).
```
npm config set @ai-nc:registry=https://npm.pkg.github.com/ai-nc
```

2. Build your project normally with `@ai-nc` dependencies as above.

This is super easy to add to a build script. For example the `amplify.yml` for deployment on AWS Amplify could be:

```
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm config set @ai-nc:registry=https://npm.pkg.github.com/ai-nc
        - npm install
    build:
      commands:
        - npm run build
  artifacts:
    baseDirectory: dist
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```
