1. Run [`winjs-control-apis`](https://github.com/winjs/winjs-control-apis) on the latest `winjs.d.ts` file. This will generate data about the WinJS control API surface that `react-winjs` can consume.
2. Replace the [definition of `RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) with the output from the tool.
3. View the diff of your changes to `react-winjs.js`.

  #### Changed Controls

  Note any controls that were added or removed from [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461). These controls should be added or removed from [`ControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L2362-L2661) near the bottom of the file as appropriate.

  #### Changed Properties

  Each property in [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) is automatically mapped to a [`PropHandler`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1766-L2085) which describes how each react-winjs component's prop gets converted to the WinJS control's property. Most get mapped to [`PropHandlers.property`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1767-L1780). Those that begin with `on` are assumed to be events and get mapped to [`PropHandlers.event`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1839-L1852).

  Note any properties that were added, removed, or edited in [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) in the diff. If the `PropHandler` it'll be assigned by default based on the description above isn't appropriate or if you'd like to add an additional prop to the react-winjs component to make usage from React more convenient, you'll need to specify an appropriate `PropHandler` in [`ControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L2362-L2661) near the bottom of the file. Review the built-in list of [`PropHandlers`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1766-L2085) to see if there's one you can use.

4. [`package.json`](/winjs/react-winjs/blob/master/package.json). Update the [version number of WinJS](/winjs/react-winjs/blob/a26aab728877f4d3e59a874d6fc5dc7637071f06/package.json#L21) in `peerDependencies` in the [`package.json`](/winjs/react-winjs/blob/master/package.json) file.

5. [`README.md`](/winjs/react-winjs/blob/master/README.md). Update all references to the WinJS version in [`README.md`](/winjs/react-winjs/blob/master/README.md).

6. [examples](/winjs/react-winjs/tree/master/examples).
  - Update each [example](/winjs/react-winjs/tree/master/examples) to use the latest version of WinJS.
  - Update each [example](/winjs/react-winjs/tree/master/examples) based on API changes that occurred in WinJS.
  - Add examples to the [showcase example](/winjs/react-winjs/tree/master/examples/showcase) based on new APIs in WinJS.

7. Update the [Documentation](Documentation)

As a reference, here's the commit which updated react-winjs to WinJS 4.4: [0cd339](https://github.com/winjs/react-winjs/commit/0cd339aff891b798d605ca6e8510440edd713674)