When extended property is set to true, the URL-encoded data will be parsed with the qs library.

On the contrary,

when extended property is set to false, the URL-encoded data will instead be parsed with the querystring library.

The difference between `qs library` and `querystring library`
qs library allows you to create a nested object from your query string.

var qs = require("qs")
var result = qs.parse("person[name]=bobby&person[age]=3")
console.log(result) // { person: { name: 'bobby', age: '3' } }


query-string library does not support creating a nested object from your query string.

var queryString = require("query-string")
var result = queryString.parse("person[name]=bobby&person[age]=3")
console.log(result) // { 'person[age]': '3', 'person[name]': 'bobby' }


qs library will not filter out '?' from the query string.

var qs = require("qs")
var result = qs.parse("?a=b")
console.log(result) // { '?a': 'b' }


query-string library will filter out '?' from the query string.

var queryString = require("query-string")
var result = queryString.parse("?a=b")
console.log(result) // { a: 'b' }
