# How to Use

The project uses [**GulpJS**](https://gulpjs.com/) to do the building automatically so it all comes down to a few commands. That said, you must be comfortable with using a [**CLI**](https://www.w3schools.com/whatis/whatis_cli.asp).

## Build Prerequisites
In order to build the NOA Project, you will need a few tools

- [**Git**](https://git-scm.com/)
- [**NodeJS**](https://nodejs.org/en/), **64-Bit**, `Latest LTS Version`
- **NPM Package Manager**, which comes with **NodeJS**
- [**NVM**](https://github.com/creationix/nvm), this is `OPTIONAL` however, would help out in the long run
- [**VSCode**](https://code.visualstudio.com/), this is `RECOMMENDED` to keep all settings and styles in check
   - Could use **Atom** or anything else but you are responsible for keeping to the Style of the Code

## Background Knowledge
Knowledge required to Contribute to this program is plain and simple:
- [**TypeScript**](https://www.typescriptlang.org/), `REQUIRED`
- [**JavaScript**](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [**ElectronJS**](https://electronjs.org/), `RECOMMENDED`
- [**GulpJS**](https://gulpjs.com/), `OPTIONAL`

## Getting the Resources
First you need to Fork the [**NOA Repository**](https://github.com/Ciaxur/NOA), then clone it locally.

``` bash
git clone https://github.com/<<<your-github-account>>>/NOA.git
```

## Build & Run
``` bash
npm install                 # Install Dependencies
npm run build               # Build NOA Application
npm run start-server&       # Run Server-Side In Background
npm run start&              # Launch a Client Instance
```