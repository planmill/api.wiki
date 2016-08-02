### x-PLANMILL HTTP-headers

All http-headers starting with x-PLANMILL- are specific to PlanMill's API only. 

Other headers are standard HTTP 1.1 specification or user agent specific headers.

See required headers from each resource's documentation. Using the headers is required to keep the data consistent and correct.

## Content-type -header

The API consumes and produces data only in JSON format, except some endpoints like reports and invoices which support also PDF, CSV and other types. Always supply the Content-Type header in requests which have JSON content and provide the character encoding of the request entity (UTF-8). 

