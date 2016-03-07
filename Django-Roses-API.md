These examples use httppie to demo the API (as does the [DRF Doco](http://www.django-rest-framework.org/tutorial/1-serialization/#testing-our-first-attempt-at-a-web-api). To install that you do this 

`pip install httpie`

## Species List

`http http://127.0.0.1:8000/api/species/`

## Species Fetch One

`http http://127.0.0.1:8000/api/species/1/`

## Update a Species Object

Here we update the value of the `binomial_nomenclature` and `height_and_spread` attributes of the Species object with unique id=3.

The method used here is based on [this example from the HTTPIE documentation](https://github.com/jkbrzt/httpie#redirected-input) .

`echo '{"binomial_nomenclature": "Ha Me 1", "height_and_spread": "6m"}' |  http --verbose  PUT  http://127.0.0.1:8000/api/species/3/`

## Insert a Species Object

`echo '{"binomial_nomenclature": "nouveux TBD0", "height_and_spread": "6m"}' |  http --verbose  POST  http://127.0.0.1:8000/api/species/`

## Delete a Species Object

`http --verbose  DELETE  http://127.0.0.1:8000/api/species/9/`

