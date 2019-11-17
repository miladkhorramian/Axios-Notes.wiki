A simple Axios get request to fetch first 5 elements and get their data in console:
`axios.get('https://jsonplaceholder.typicode.com/todos?_limit=5')
   .then(res => console.log(res.data))
   .catch(err => console.err(err));`

____limit=5: to get first five elements___
___res.data: to get data attributes___