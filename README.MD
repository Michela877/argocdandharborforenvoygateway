INSTALLARE HARBOR
non serve questo comando messo solo per utility
KUBE_EDITOR="nano" kubectl edit svc envoy-envoy-gateway-system-public-gateway-b3b5c242 -n envoy-gateway-system

helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.6.0 -n envoy-gateway-system --create-namespace    


kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml

kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'



helm install harbor harbor/harbor \
  --namespace harbor \
  --set expose.type=clusterIP \
  --set expose.tls.enabled=true \
  --set expose.tls.auto.enabled=true \
  --set expose.tls.auto.commonName=test.local \
  --set expose.tls.auto.subjectAltNames[0]=test.local \
  --set expose.tls.auto.subjectAltNames[1]=192.168.178.129 \
  --set externalURL=https://test.local \
  --set harborAdminPassword=Harbor12345

per accedere 

Username: admin
Password: Harbor12345

questo estrae i certificati da harbor nginx dell'helm ma si puo usare anche altro si mettono solo per utility utilizzare quello generico sotto mi raccomando i certificati estratti hanno il cin con test.local se li crei metti per tutto
kubectl get secret harbor-nginx -n harbor -o jsonpath="{.data.tls\.crt}" | base64 --decode > tls.crt
kubectl get secret harbor-nginx -n harbor -o jsonpath="{.data.tls\.key}" | base64 --decode > tls.key
kubectl get secret harbor-nginx -n harbor -o jsonpath="{.data.ca\.crt}" | base64 --decode > ca.crt

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=*.local" \
  -addext "subjectAltName=DNS:*.local,DNS:test.local,DNS:argocd.local"


# Crea il Secret per Envoy Gateway
kubectl create secret tls harbor-tls \
  --namespace envoy-gateway-system \
  --cert=tls.crt \
  --key=tls.key \
  --dry-run=client -o yaml | kubectl apply -f -

# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy-gateway-class
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
# 4️⃣ Gateway (LoadBalancer)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public-gateway
  namespace: envoy-gateway-system
spec:
  gatewayClassName: envoy-gateway-class
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All  # AGGIUNGI
    - name: https
      protocol: HTTPS
      port: 443
      tls:
        mode: Terminate
        certificateRefs:
          - name: harbor-tls
            kind: Secret
      allowedRoutes:
        namespaces:
          from: All  # AGGIUNGI

il pod harbor e il nginx che fa il redirect di tutti i servizi 

# harbor-complete-route.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: harbor-complete
  namespace: harbor
spec:
  parentRefs:
  - name: public-gateway
    namespace: envoy-gateway-system
    sectionName: https
  hostnames:
  - "test.local"
  rules:
  # 1. API routes → harbor-core
  - matches:
    - path:
        type: PathPrefix
        value: /api/
    - path:
        type: PathPrefix
        value: /service/
    - path:
        type: PathPrefix
        value: /v2/
    backendRefs:
    - name: harbor-core
      namespace: harbor
      port: 80

  # 2. Authentication routes → harbor-core
  - matches:
    - path:
        type: PathPrefix
        value: /c/
    backendRefs:
    - name: harbor-core
      namespace: harbor
      port: 80

  # 3. UI routes → harbor-portal
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: harbor-portal
      namespace: harbor
      port: 80




DA QUI ISTRUZIONI PER ARGOCD INSTALLAZIONE

DA RICORDARSI DI CONFIGURARE GLI HOSTS SU TUTTI I PC CAVOLO

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch configmap argocd-cm -n argocd --type='merge' -p='{"data":{"url":"https://argocd.local:30710"}}'
kubectl patch configmap argocd-cmd-params-cm -n argocd --type='merge'   -p='{"data":{"server.insecure":"true"}}'
kubectl rollout restart deployment argocd-server -n argocd


kubectl logs deployment/argocd-server -n argocd

i certificati si puo usare quello di harbor gia fatto sopra
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=*.local" \
  -addext "subjectAltName=DNS:*.local,DNS:test.local,DNS:argocd.local"

kubectl create secret tls harbor-tls \
  --namespace envoy-gateway-system \
  --cert=tls.crt \
  --key=tls.key



apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: argocd-route
  namespace: argocd
spec:
  parentRefs:
  - name: public-gateway
    namespace: envoy-gateway-system
    sectionName: https
  hostnames:
  - "test.local"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: argocd-server
      port: 80



ARGOCD_PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
echo "Password ArgoCD: $ARGOCD_PASSWORD"






questo sotto non funziona bene
PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d 2>/dev/null || echo "admin")

# Port-forward
echo "ArgoCD installato!"
echo "Password: $PASSWORD"
echo "Esegui: kubectl port-forward svc/argocd-server -n argocd 8080:80"
echo "Accedi a: http://localhost:8080"
