# Deploy de Aplicação Full-Stack no Kubernetes — Sistema de Mensagens (IFPB)

Projeto individual de implantação de uma aplicação web completa (**Frontend**, **Backend** e **Banco de Dados**) em um cluster **Kubernetes** local utilizando **Kind**, com exposição externa ao cluster via **NGINX Ingress Controller** (acesso por hostname dedicado, sem `port-forward`), separação por namespaces, gerenciamento de configurações com **ConfigMap** e **Secret**, **alta disponibilidade** e **persistência de dados**.

---

## 1. Arquitetura da Solução

A aplicação é composta por três camadas distribuídas em dois namespaces (`app` e `database`):

```text
Usuário ([http://luis.local](http://luis.local))
        │
        ▼
NGINX Ingress Controller (app-ingress | host: luis.local | namespace: app)
 ├── /      ──► frontend-service (ClusterIP:80)   ──► Deployment frontend (2 réplicas)
 └── /api   ──► backend-service  (ClusterIP:5000) ──► Deployment backend  (2 réplicas)
                                                               │
                                                               ▼
                                              (ConfigMap + Secret | DNS interno)
                                                               │
                                                               ▼
                                          postgres-service.database.svc.cluster.local:5432
                                                               │
                                                               ▼
                                          StatefulSet postgres (1 réplica | namespace: database)
                                                               │
                                                               ▼
                                                  PVC postgres-pvc (1Gi | RWO)
```

### Principais Recursos Utilizados
- **Namespaces:** `app` (frontend, backend e ingress) e `database` (PostgreSQL).
- **Workload:** `Deployment` com 2 réplicas para o frontend e 2 réplicas para o backend; `StatefulSet` com 1 réplica para o banco de dados.
- **Rede:** `Service` do tipo `ClusterIP` para comunicação interna e `Ingress` (`nginx`) com hostname `luis.local` roteando `/` para o frontend e `/api` para o backend, sem necessidade de `kubectl port-forward`.
- **Configuração e Segurança:** `ConfigMap` (`backend-config`) para variáveis não sensíveis e `Secret` (`backend-secret` e `postgres-secret`) para credenciais.
- **Armazenamento:** `PersistentVolumeClaim` (`postgres-pvc`, 1Gi) montado em `/var/lib/postgresql/data` (`subPath: pgdata`).
- **Confiabilidade (Bônus):** `readinessProbe`, `livenessProbe` e definição de `requests`/`limits` de CPU e memória em todos os containers.

---

## 2. Imagens Docker Publicadas

As imagens customizadas foram construídas e publicadas em repositórios públicos no Docker Hub:

- **Backend:** `luish083/kube-backend:v1`
- **Frontend:** `luish083/kube-frontend:v1` *(build realizado com `VITE_API_URL=` vazio para consumo relativo via `/api` no Ingress)*
- **Banco de Dados:** `postgres:15` (imagem oficial)

---

## 3. Estrutura do Repositório

```text
projeto-k8s-deploy/
├── kind-config.yaml
├── namespace.yaml
├── database/
│   ├── secret.yaml
│   ├── pvc.yaml
│   └── statefulset.yaml
├── backend/
│   ├── configmap.yaml
│   ├── secret.yaml
│   └── deployment.yaml
├── frontend/
│   └── deployment.yaml
├── ingress/
│   └── ingress.yaml
├── prints/
│   ├── 01-dockerhub.png
│   ├── 02-recursos-k8s.png
│   ├── 03-healthcheck.png
│   ├── 04-app-funcionando.png
│   ├── 05-alta-disponibilidade.png
│   ├── 06-persistencia-delete.png
│   ├── 07-persistencia-dados.png
│   └── 08-health-checks.png
└── README.md
```

---

## 4. Pré-requisitos

- [Docker](https://docs.docker.com/)
- [Kind](https://kind.sigs.k8s.io/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

## 5. Passo a Passo para Execução

### 5.1. Criar o cluster Kind e instalar o NGINX Ingress Controller

Na raiz do repositório (`projeto-k8s-deploy/`), execute:

```bash
kind create cluster --name projeto-k8s --config kind-config.yaml

kubectl apply -f [https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml](https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml)

sleep 5
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### 5.2. Imagens do Docker Hub (Download Automático ou Pré-carregamento)

Os manifestos (`backend/deployment.yaml`, `frontend/deployment.yaml` e `database/statefulset.yaml`) já referenciam diretamente as imagens públicas no Docker Hub, portanto o Kubernetes realiza o download (`pull`) automaticamente ao aplicar os arquivos.

Caso prefira baixar as imagens antecipadamente e importá-las manualmente para dentro do cluster Kind (útil para acelerar a subida dos pods ou evitar limites de requisição do Docker Hub), execute:

```bash
docker pull luish083/kube-backend:v1
docker pull luish083/kube-frontend:v1
docker pull postgres:15

kind load docker-image luish083/kube-backend:v1 --name projeto-k8s
kind load docker-image luish083/kube-frontend:v1 --name projeto-k8s
kind load docker-image postgres:15 --name projeto-k8s
```

### 5.3. Criar os Namespaces

```bash
kubectl apply -f namespace.yaml
```

### 5.4. Implantar o Banco de Dados (PostgreSQL)

```bash
kubectl apply -f database/
kubectl rollout status statefulset/postgres -n database
```

### 5.5. Implantar Backend, Frontend e Ingress

```bash
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/

kubectl rollout status deployment/backend -n app
kubectl rollout status deployment/frontend -n app
```

### 5.6. Configurar o Hostname Local (`/etc/hosts`)

Para acessar a aplicação pelo domínio configurado no Ingress (`luis.local`) sem utilizar `port-forward`, adicione o mapeamento no `/etc/hosts`:

```bash
echo "127.0.0.1 luis.local" | sudo tee -a /etc/hosts
getent hosts luis.local
```

### 5.7. Verificar todos os recursos no cluster

```bash
kubectl get all,pvc,secret -n database
kubectl get all,cm,secret,ingress -n app
```

### 5.8. Acessar a Aplicação

- **Interface Web:** `http://luis.local`
- **Healthcheck da API:** `http://luis.local/api/health`

---

## 6. Testes Realizados

### 6.1. Saúde da API e Funcionamento da Aplicação
- Executado `curl -i http://luis.local/api/health`, retornando `HTTP/1.1 200 OK` com `{"status":"ok"}`.
- Acessada a interface **Sistema de Mensagens - IFPB** em `http://luis.local`, realizando o cadastro e a listagem de mensagens no banco PostgreSQL.

### 6.2. Teste de Alta Disponibilidade (Backend)
Com 2 réplicas ativas no `Deployment` do backend, um dos pods foi excluído manualmente:

```bash
POD_BACKEND=$(kubectl get pods -n app -l app=backend -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD_BACKEND" -n app
curl -s [http://luis.local/api/health](http://luis.local/api/health) && echo ""
kubectl get pods -n app -l app=backend -w
```

- **Resultado:** A API continuou respondendo `{"status":"ok"}` imediatamente sem indisponibilidade, enquanto o Kubernetes recriou automaticamente a segunda réplica até o estado `1/1 Running`.

### 6.3. Teste de Persistência de Dados (PostgreSQL + PVC)
Com mensagens já gravadas na aplicação, o pod do banco de dados foi excluído:

```bash
kubectl delete pod postgres-0 -n database
kubectl rollout status statefulset/postgres -n database
```

- **Resultado:** Após o `StatefulSet` recriar o pod `postgres-0` e remontar o volume `postgres-pvc`, a página `http://luis.local` foi atualizada e todas as mensagens cadastradas permaneceram intactas.

---

## 7. Evidências (Prints)

### 1. Imagens Públicas no Docker Hub
Repositórios públicos `luish083/kube-backend` e `luish083/kube-frontend` publicados com a tag `v1`.
![Repositórios no Docker Hub](./prints/01-dockerhub.png)

### 2. Recursos do Cluster Kubernetes
Todos os pods, services, PVC, ConfigMaps, Secrets e Ingress (`luis.local`) em execução nos namespaces `database` e `app`.
![Recursos nos namespaces database e app](./prints/02-recursos-k8s.png)

### 3. Healthcheck da API via Ingress
Validação do endpoint `GET http://luis.local/api/health` retornando `HTTP 200 OK` com conexão ativa ao PostgreSQL.
![Healthcheck da API](./prints/03-healthcheck.png)

### 4. Aplicação Web em Funcionamento
Interface React acessível em `http://luis.local` com cadastro e listagem de mensagens integrados ao backend e ao banco de dados.
![Aplicação funcionando no navegador](./prints/04-app-funcionando.png)

### 5. Teste de Alta Disponibilidade (Backend)
Remoção manual de uma réplica do pod `backend`, mantendo a API respondendo normalmente enquanto o `Deployment` recria automaticamente o pod.
![Teste de alta disponibilidade do backend](./prints/05-alta-disponibilidade.png)

### 6. Teste de Persistência — Reinicialização do Banco
Exclusão e recriação automática do pod `postgres-0` gerenciado pelo `StatefulSet` no namespace `database`.
![Exclusão e recriação do pod postgres-0](./prints/06-persistencia-delete.png)

### 7. Teste de Persistência — Dados Mantidos
Aplicação atualizada no navegador após o retorno do PostgreSQL, comprovando que as mensagens permaneceram salvas graças ao `postgres-pvc`.
![Dados preservados após reinicialização do banco](./prints/07-persistencia-dados.png)

### 8. Health Checks e Gestão de Recursos (Bônus)
Verificação nos manifestos YAML comprovando a configuração de `readinessProbe`, `livenessProbe` e `resources` nas três camadas da aplicação (`backend`, `frontend` e `database`).
![Configuração de readinessProbe, livenessProbe e resources nos manifestos](./prints/08-health-checks.png)

---

## 8. Boas Práticas e Recursos Extras

- **Health Checks (`readinessProbe` e `livenessProbe`):** configurados nos três componentes (`backend`, `frontend` e `postgres`), garantindo que o tráfego só seja roteado para pods saudáveis e que containers travados sejam reiniciados automaticamente.
- **Gestão de Recursos (`resources`):** definição de `requests` e `limits` de CPU e memória em todos os workloads (`backend`, `frontend` e `database`), evitando consumo excessivo no cluster.
- **Isolamento por Namespaces:** separação lógica entre a camada de aplicação (`app`) e a camada de dados (`database`).
- **Exposição via Ingress com Hostname Dedicado:** roteamento HTTP por nome (`luis.local`) na porta `80` sem necessidade de `kubectl port-forward`.

---

## 9. Limpeza do Ambiente (Opcional)

Para remover o cluster local e a entrada do `/etc/hosts` após os testes:

```bash
kind delete cluster --name projeto-k8s
sudo sed -i '/luis\.local/d' /etc/hosts
```
