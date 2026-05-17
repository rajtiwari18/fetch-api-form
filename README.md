# POST Form Data with Fetch API

Captures HTML form inputs and sends them as a JSON POST request using vanilla JavaScript — no libraries needed.

## How it works
1. `FormData` grabs all form inputs
2. `Object.fromEntries()` converts it to a plain object
3. `fetch()` sends it as a POST request with JSON headers
4. Response is logged in the browser console

## Run it
Just open `index.html` in your browser. No setup required.

## API Key
Uses [reqres.in](https://reqres.in) as a mock API. Get a free key at [app.reqres.in/api-keys](https://app.reqres.in/api-keys) and replace `YOUR_API_KEY` in the code.
