Currently Python, R, and Go are supported. You can define the primary language of your application in `config.yml` which will be used to install dependencies, if applicable.

|     language    |    install command  |
| :----------------: | --------------------|
|     Python      | `pip install -r requirements.txt` |
|       R         | None. Simply check for existence of packages in your script(s) and install if necessary |
|      Go         | `go get ./...` |
