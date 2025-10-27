## Neetcode Gigabyte

This repo is made for the ones who want to take it up a notch. We don't do small data here, this repo is for running even simplistic problems like checking palindrome at a scale

### Structure

Each folder is named after the problem code

Each folder will have a 

solutions folder -> every solution must be solution.[file extension]

`validate.sh` -> validate your solution against data

`generate-data.sh` ->  will generate valid data for the size defined

### Data generation

Run ```./generate-data.sh --test-cases=[0-100M]```

It will output expected data size and wait for your input [yes/no]

You can also pass `--yolo` to say yes


### Validation

Run `./validate.sh --fileExtension=js,py,etc`

This will run your solution and validate it against the generated-data and give you a list of failed test cases


### Global scripts

You can run global validate and generate-data but you must know that it will take a lot of time and space

But you can also run with `--problems=[comma separated problemCodes/folderNames]` to run only a select few

### Results

Each run will have it's unique id preceded by `global-[language]-[id]-[timestamp]` for global and `local-[language]-[id]-timestamp` for local run

Each result of each run will be saved in individual folder

All global runs will also generate a summary with global folder as well

Since this can increase a lot of data and can be annoying to delete, you can use the `./purge-runs.sh` script to remove all runs


## CONTRIBUTING GUIDE

Be respectful, attack the problem, not the person, respond with facts, not emotions and make sure your code is written to the best of your ability (this is not a job, it's a hobby)