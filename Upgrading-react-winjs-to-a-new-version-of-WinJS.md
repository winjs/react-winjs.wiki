1. Run [`winjs-control-apis`](https://github.com/rigdern/winjs-control-apis) on the latest `winjs.d.ts` file. This will generate data about the WinJS control API surface that `react-winjs` can consume.
2. Replace the [definition of `RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) with the output from the tool.
3. View the diff of your changes to `react-winjs.js`.

  #### Changed Controls

  Note any controls that were added or removed from [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461). These controls should be added or removed from [`ControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L2362-L2661) near the bottom of the file as appropriate.

  #### Changed Properties

  Each property in [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) is automatically mapped to a [`PropHandler`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1766-L2085) which describes how each react-winjs component's prop gets converted to the WinJS control's property. Most get mapped to [`PropHandlers.property`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1767-L1780). Those that begin with `on` are assumed to be events and get mapped to [`PropHandlers.event`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1839-L1852).

  Note any properties that were added, removed, or edited in [`RawControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L3-L1461) in the diff. If the `PropHandler` it'll be assigned by default based on the description above isn't appropriate or if you'd like to add an additional prop to the react-winjs component to make usage from React more convenient, you'll need to specify an appropriate `PropHandler` in [`ControlApis`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L2362-L2661) near the bottom of the file. Review the built-in list of [`PropHandlers`](https://github.com/winjs/react-winjs/blob/e5fc2689391263550685866e169d8c50d31bb51e/react-winjs.js#L1766-L2085) to see if there's one you can use.

4. Update the [Documentation](Documentation) and [examples](https://github.com/winjs/react-winjs/tree/master/examples) if needed.