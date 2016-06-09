In order to test the controller, locust can be used. A [locust test file](https://github.com/IrimieBogdan/cloud-controller/tree/master/testing) is provided.

The script can be run with the following syntax:
`locust -H <targetAddress:port> -f <Locust script>`

E.g. `locust -H http://192.168.56.120:80 -f cloudControllerLocustTester.py`