# Models

## The DasRequestBody object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"DasRequestBody":{"type":"object","properties":{"filter":{"type":"object","properties":{}},"sort":{"type":"array","properties":{}},"next_page_token":{"type":"string","properties":{}}}}}}}
```

## The JsonElement object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"JsonElement":{"type":"object","properties":{}}}}}
```

## The JsonArray object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"JsonArray":{"type":"array","properties":{}}}}}
```

## The ErrorResponse object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"ErrorResponse":{"type":"object","properties":{"err_msg":{"type":"string"},"err_extra":{"$ref":"#/components/schemas/JsonArray"}},"required":["err_msg","err_extra"]},"JsonArray":{"type":"array","properties":{}}}}}
```

## The DasResponseBodyMetadata object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"DasResponseBodyMetadata":{"type":"object","properties":{"total_count":{"type":"integer","format":"int32"},"filter_count":{"type":"integer","format":"int32"},"next_page_token":{"type":"string"}}}}}}
```

## The DasResponseBody object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"DasResponseBody":{"type":"object","properties":{"data":{"$ref":"#/components/schemas/JsonArray"},"metadata":{"$ref":"#/components/schemas/DasResponseBodyMetadata"}},"required":["data","metadata"]},"JsonArray":{"type":"array","properties":{}},"DasResponseBodyMetadata":{"type":"object","properties":{"total_count":{"type":"integer","format":"int32"},"filter_count":{"type":"integer","format":"int32"},"next_page_token":{"type":"string"}}}}}}
```

## The Map object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Map":{"type":"object","properties":{}}}}}
```

## The Map\_String object

```json
{"openapi":"3.1.0","info":{"title":"Data Security Posture Management APIs","version":"Cortex XSIAM 3.5"},"components":{"schemas":{"Map_String":{"type":"string"}}}}
```
