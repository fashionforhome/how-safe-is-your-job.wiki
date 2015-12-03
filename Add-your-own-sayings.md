The sayings are currently just .json files lying under frontend/dist/sayings. They should later be managed by a REST service.<br/>
But for now you can add new sayings by:

1. Add a new entry to frontend/dist/sayings/index.json
e.g. `{
  "0": "General",
  "1": "Luftfahrt (DE)"
}` becomes `{
  "0": "General",
  "1": "Luftfahrt (DE)",
  "2": "Aviation"
}`
2. Add a new JSON containing the sayings e.g. frontend/dist/sayings/2.json in the format of [0.json](https://github.com/fashionforhome/how-safe-is-your-job/blob/master/frontend/dist/sayings/0.json) 