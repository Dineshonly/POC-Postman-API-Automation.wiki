newman run "CollectionsName.postman_collection.json" -e "QA_environment.json" --folder "1. Tests/1. Regression" -r htmlextra --reporter-htmlextra-export "Regression-Report.html"


newman run "CollectionsName.postman_collection.json" -e "QA_environment.json" --folder "1. Tests/2. Sanity" -r htmlextra --reporter-htmlextra-export "Sanity-Report.html"


- script: |
    newman run "POC-Postman-API-Automation/CollectionsName.postman_collection.json" -e "POC-Postman-API-Automation/QA_environment.json" --folder "1. Tests/1. Regression" -r htmlextra --reporter-htmlextra-export "POC-Postman-API-Automation/Regression-Report.html"
  displayName: 'Run Regression Tests'

- script: |
    newman run "POC-Postman-API-Automation/CollectionsName.postman_collection.json" -e "POC-Postman-API-Automation/QA_environment.json" --folder "1. Tests/2. Sanity" -r htmlextra --reporter-htmlextra-export "POC-Postman-API-Automation/Sanity-Report.html"
  displayName: 'Run Sanity Tests'