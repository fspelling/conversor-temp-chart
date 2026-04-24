# **🚀 Conversor de Temperatura - Helm Chart**

Este repositório contém um Helm Chart para deploy da aplicação Conversor de Temperatura em um cluster Kubernetes.

O objetivo deste projeto é demonstrar boas práticas de:

- Deploy com Helm
- Configuração de NetworkPolicy
- Uso de Ingress
- Estruturação de values.yaml
- Fundamentos de observabilidade e escalabilidade (HPA-ready)

## **📦 Estrutura do Projeto**

```markdown
.
├── src/
│   ├── charts/
│   ├── templates/
│   │   ├── _helpers.tpl
│   │   ├── deployment.yaml
│   │   ├── hpa.yaml
│   │   ├── ingress.yaml
│   │   ├── networkpolicy.yaml
│   │   ├── NOTES.txt
│   │   └── service.yaml
│   ├── .helmignore
│   ├── Chart.yaml
│   └── values.yaml
└── README.md
```

## **⚙️ Pré-requisitos**

Antes de começar, você precisa ter:

- Kubernetes cluster (ex: kind, k3d, minikube)
- Helm instalado
- kubectl configurado

## **🚀 Instalação**

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/conversor-temperatura.git
cd conversor-temperatura
```

Instale o chart:

```bash
helm install conversao ./conversor-temp-chart/src
```

## **🔄 Upgrade**

Para aplicar mudanças:

```bash
helm upgrade conversao ./conversor-temp-chart/src
```

## **❌ Remoção**

```bash
helm uninstall conversao
```

## **⚙️ Configuração (values.yaml)**

Principais configurações disponíveis:

### 📌 Aplicação

```yaml
replicaCount: 1

image:
  repository: fspelling/conversao-temperatura
  tag: v1
```

### 🌐 Service

```yaml
service: 
  type: LoadBalancer 
  port: 80 
  targetPort: 8080
```

### 🌍 Ingress

```yaml
ingress:
  enabled: true
  hosts:
    - host: conversao.local
```

### 🔐 NetworkPolicy

```yaml
networkPolicy:
  enabled: true
  policyTypes:
    - Ingress
    - Egress
```

Controla o tráfego de entrada e saída dos Pods.

### 📈 Autoscaling (HPA)

```yaml
autoscaling:
  enabled: false
```

Preparado para uso com Horizontal Pod Autoscaler.

## **🔐 Segurança**

Este chart suporta:

- NetworkPolicy para controle de tráfego
- Isolamento de comunicação entre pods

## **👨‍💻 Autor**

Desenvolvido como parte de estudos em DevOps e Kubernetes.