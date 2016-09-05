This page is to be used to communicate upcoming changes we intend to introduce to Hoverfly as well as how these new features will impact usage of Hoverfly.

If you have any concerns, questions or feedback regarding any of the changes listed below, please get in contact with us using either Github Issues or by posting in Gitter.

#v0.9.0
The key focus of v.0.9.0 is to consolidate. The past several months we've introduced several new features and new data schemas to back these features. Pre v0.9.0, all of these schemas are slightly disparate and make it more complicated to share and import simulations.


##Delays
One of the features previously added to Hoverfly was delays. This gave the ability to apply delays to particular request/response pairs without the need of middleware.
###Change to schema
The JSON schema originally introduced for this feature was fairly minimal and did not conform to the other JSON schemas being used at this time.
```
{
  "data": [
    {
      "httpMethod": "POST",
      "urlPattern": ".\/api",
      "delay": 2000
    }
  ]
}
```
This schema is inconsistent. It does not use the same fields as recordings or templates.

The schema we are suggesting for v0.9.0 follows the template schema with optional fields.
```
{
  "data": [
    {
      "method": "POST",
      "path": "/api",
      "delay": 2000
    }
  ]
}
```
###Replacing regex
Another change we intend to make regarding delays and Hoverfly is removing Regex. It is our opinion that Regex isn't always the easiest to work with. The feedback we have received has been people being unsure if their Regex delays are working.

Recently, we introduced a much simpler style of matching to request templates in which you could substitute any number of characters with a UNIX style * wildcard. We feel that this is the most user friendly way to substitute characters.

```
{
  "data": [
    {
      "method": "POST",
      "path": "/api/*",
      "delay": 2000
    }
  ]
}
```