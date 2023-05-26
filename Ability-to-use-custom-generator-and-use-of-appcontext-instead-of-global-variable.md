### Ability to make use of custom generator or create new generator

API’s are enhanced with ability to use existing generator or create new generator

Before this change - each api relied on parameters such as yml_files, csv_files, template_mds, output_dir from API request

instead of specifying this every request - common set of inputs are stored in app/utils/generator.json file in the project

```json
"generator_id": 1,
        "generator_data": {
            "yml_files": [
                "data/prompts/prompts.yml"
            ],
            "csv_files": [
                "data/csv/file_info.csv"
            ],
            "template_mds": [
                "data/templates/template.md"
            ],
            "output_dir": "output"
        }
```

so instead of explicitly giving the params in request, only generator_id can be specified and the matching params are fetched from file

suppose the json file doesn’t have set of inputs you need in this case if generator_data is specified in request it will add new entry to json file as well as use that for processing

```python
import http.client
import json

conn = http.client.HTTPSConnection("localhost", 5000)
payload = json.dumps({
  "file_path": "output/solution-abandoned-farmland-restoration.md",
  "markdown": "## Edited section",
  "start_line": 10,
  "end_line": 15,
  "generator_data": {
    "yml_files": [
      "data/prompts/prompts2.yml"
    ],
    "csv_files": [
      "data/csv/file_info2.csv"
    ],
    "template_mds": [
      "data/templates/template2.md"
    ],
    "output_dir": "leif_test"
  }
})
headers = {
  'Content-Type': 'application/json'
}
conn.request("POST", "/edit_file", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

**Scope for improvement:**

As of now there is no built in logic to avoid duplicate entries in file so file can have same set of parameters with different generator_id, this will be mitigated when the logic is moved to database/ persistent storage.

***

### Use app_context to create Climate_Tech_Handbook

use app context instead of global variable
```python
#set Climate_Tech_Handbook in current_app
#current_app is the global variable provided by flask
with app.app_context():
    current_app.Climate_Tech_Handbook= create_generator(yml_files, csv_files, template_mds, output_dir)
#to access global variable
from flask import current_app
current_app.Climate_Tech_Handbook
```


Proof of testing after change:

![image](https://github.com/climate-tech-handbook/data-magic/assets/16798480/5133111c-4e67-4a86-99b0-99555789964e)

![image](https://github.com/climate-tech-handbook/data-magic/assets/16798480/50917684-b9c3-44f0-9c08-3a4a4e2e1206)

![image](https://github.com/climate-tech-handbook/data-magic/assets/16798480/add8eabc-9680-4bd8-9b1c-cbb67b46729c)

![image](https://github.com/climate-tech-handbook/data-magic/assets/16798480/d87621f3-6ec2-400f-870b-6caf062a0d2d)




