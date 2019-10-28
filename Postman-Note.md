global environment
URL        10.57.241.140:9876
token      token-p8lmf:7s2h5sf889nhdk7vwk69kxtx4x65hfgtr5l868djfjq9g7qls995jg
clusterid  c-q87xk

header
clusterid  {{clusterid}}

http://{{URL}}/project/kevin-project/namespace/api-space/service

{
	"name": "reviews",
	"image": "10.62.164.168:5000/examples-bookinfo-reviews-v3:1.12.0",
        "labels":{
         "app":"reviews",
         "version":"v3"
    	},
	"environment": {
    },
	"ports": {
		"port0": 9080
	},
	"scale": 1,
	"max_replicas": 5,
	"min_replicas": 1,
	"target_cpu": 30,
	"circuitbreaker": "enabled",
	"loadbalancer": "LEAST_CONN",
	"port_list": [[80, 8080], [90, 9090]],
	"connecttimeout": 10000,
	"maxconnections": 100
}