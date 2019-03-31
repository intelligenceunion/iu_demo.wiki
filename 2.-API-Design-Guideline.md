## RESTFUL!
All API in falcon should follow the RESTFUL style as much as possible.
Core part:
1. API endpoint should be a "resource" (a noun, not verb)
2. Action should be described by HTTP method:
    * POST - Create resource (Not idempotent)
    * GET - Get resource information (Idempotent)
    * PUT - Update resource (Replace / Upsert) (Idempotent)
    * PATCH - Partially update resource (Idempotent)
    * DELETE - Delete resource (Not idempotent)
3. For special case, support a customVerb by using ":<customVerb>" suffix in your endpoint.
    * Reference [Google API: custom method](https://falcon.readthedocs.io/en/stable/user/faq.html#what-is-the-recommended-way-to-map-related-routes-to-resource-classes)
    * ONLY use when standard method not apply
    * In resource class, define `on_customVerb` for it. Only POST method allowed. 
4. Design your route URL, reference [falcon FAQ](https://falcon.readthedocs.io/en/stable/user/faq.html#what-is-the-recommended-way-to-map-related-routes-to-resource-classes)

## API Schema
A JSON schema hook and middleware has been applied to perform API params validation.
Example - request body validation:
``` python
@falcon.before(JsonSchema('''
definitions:
  permission:
    type: object
    properties:
      allow: { type: boolean }
      resource: { type: string }
      actions:
        type: array
        items: { type: string }
        pattern: (GET|POST|PUT|PATCH|DELETE)
    required: [allow, resource, actions]

type: array
items:
  $ref: "#/definitions/permission"
'''))
@falcon.before(permission_required)
def on_put(self, req, resp, role_name):
  <your code>...
```
Example - Request URL param validation
``` python
class UserApi(BaseApiResource):
    URL_PARAMS_SCHEMA = UrlParamsSchema('''
    type: object
    properties:
      user_id:
        type: string
        minLength: 24
        maxLength: 24
    ''')
```
1. How to write JSON SCHEMA? [Check this.](https://json-schema.org/understanding-json-schema/reference/index.html)
2. The schema here is written in YAML format, [click here for YAML reference](https://camel.readthedocs.io/en/latest/yamlref.html)