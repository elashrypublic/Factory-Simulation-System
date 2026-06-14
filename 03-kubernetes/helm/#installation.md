to run values.yamel {Default}

helm install scada .


to run values-prod.yamel {Production}

helm install scada-prod .
  -f scada-helm/values-prod.yaml \



to run values-dev.yamel {Development}


helm install scada-dev .
  -f scada-helm/values-dev.yaml \