* Use composition with components then inheritance.

* Redux

    ## Step 1

    ```
    -> configureStore FROM @reduxjs/toolkit
        const store = configureStore();
    -> Provider from react-redux 
        <Provider store={store}>
        <App />
        </Provider>
    ```

    ## Step 2

        ```
            createSlice from  reduxjs/toolkit

            const someSlice = createSlice({
                name: 'sliceName',
                initialState : { value: boolean},
                reducers: {
                    reducer1: (state) => change state in this method 
                    reducer2: (state) => change value here
                }
            })

            // it creates actions by default

            export  const { reducer1, reducer 2} = someSlice.actions;
            export default someSlice.reducer;
            ```        
   ## Step 3

        // register reducer
        ```
        import someReducer from someSlice
        export const store = createSlice( {
            reducer: {
                customName: someReducer
            }
        })
        ```

    ## step 4
    // get the actions from reducer with custom hook
        ```

        import { useSelector, useDispatch } from 'react-redux';
         const someConst = useSelector( state => state.reducer1.value);
         ```
    // for triggering  actions 
    ```
        const dispatch = useDispatch()

        onclick = { () => dispatch(reducer1())}

    ```
 ## file organization
 * function based organization for smaller or medium size projects.
 * Feature based organization for larger projects

## react-scripts eject
 * react-scripts eject is an irreversible command provided by Create React App (CRA) that takes all the underlying build tooling hidden behind the scenes—Webpack configs, Babel presets, PostCSS rules, ESLint scripts, and testing rigs—and dumps them directly into your project's root directory.
* Virtually never in modern development. With Vite, Next.js, and modern bundlers (like Rspack or Turbopack) dominating the ecosystem, CRA itself is deprecated by the official React team.

## Recoil -> similar to redux
* Atom, useRecoilValue, useRecoilState( can create state and method ) , less verbose

## Mobx -> similar to redux
* makeAutoObservable, observer from mobx-react-lite, simpler things using OOPS concepts

## React tip
* Keep state as close as possible to the components that use it. Lift it to a parent or move it to a global store only when multiple distant components need to share it.
