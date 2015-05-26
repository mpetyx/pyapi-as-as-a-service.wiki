Welcome to the pyapi-as-as-a-service wiki!

# Documentation

|Standards For Parse | Serialisations|
|---|---|
RAMl | default
Swagger | json
Hydra | n3, json-ld
API Blueprints | default

|Standards For Serialise | Serialisations|
|---|---|
RAMl | default
Swagger | json,yaml
Hydra | n3, json-ld
API Blueprints | default

*Server Path = http://imagine.epu.ntua.gr:2015/*

## OPENi

### Method 
GET
### Fields
**to_format**
*One of the possible standards to choose* 

**serialisation_format**
*One of the possible serialisations to choose per format* 


Example for transforming to RAML
`http://imagine.epu.ntua.gr:2015/openi?to_format='raml'`

## General Transformation

### Method 
GET
### Fields
**location**
*The url path to the document to be transformed* 

**original_format**
*One of the possible standards to choose per format* 

**to_format**
*One of the possible standards to choose per format* 


Example for transforming to RAML
`http://imagine.epu.ntua.gr:2015/transform/?location=http://api-builder.tools.epu.ntua.gr/web/api-docs/Core/Account&original_format=swagger&to_format=raml`

