# Translate

A small React exercise on the Context API. Clicking a flag switches the labels of a form between English and Dutch. The texts are fixed in the components; it is not a general translation tool.

## Features

- Language selector with a US and a Dutch flag
- Form with a name field and a button whose labels follow the selected language
- Button colour supplied by a second context

## Built with

- React (Create React App), with class components
- Semantic UI styles, loaded from a CDN

## Project structure

```
src/
  contexts/LanguageContext.js      current language
  contexts/ColorContext.js         button colour
  components/App.js                language state and context providers
  components/LanguageSelector.js   flags
  components/UserCreate.js         form
  components/Field.js, Button.js   context consumers
```

## Getting started

```bash
npm install
npm start
```

The development server uses http://localhost:3000.

## Status and limitations

- Learning project from 2020. It uses older library versions and is not actively developed.
- The form does not submit or store anything.
- The build tooling (`react-scripts`) predates current Node.js releases, so an older Node.js version may be needed.
