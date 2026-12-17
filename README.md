# diagram-js Examples

This repository contains a number of examples that showcase how use and/or integrate [diagram-js](https://github.com/bpmn-io/diagram-js) into your applications.


## Build the Examples

From the repository root, use Node.js 24 LTS (24.15.0 or later) and npm 10+:

```sh
npm ci
npm run all
```

The root `all` script runs `npm run all` in every npm workspace. Register new
examples in the root `package.json` and give each example its own `all` script.


## Advanced

* [editor](./editor) - an example showcasing how to build an diagram editor powered by diagram-js


## License

MIT _(unless noted otherwise)_
