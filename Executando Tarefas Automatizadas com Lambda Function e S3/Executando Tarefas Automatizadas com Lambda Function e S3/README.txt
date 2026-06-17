# ⚡ Tarefas Automatizadas com AWS Lambda e Amazon S3

> Repositório criado como entregável do desafio de laboratório da [DIO](https://www.dio.me/), consolidando conhecimentos sobre **automação serverless** com **AWS Lambda** integrado ao **Amazon S3**, com infraestrutura provisionada via **CloudFormation**.

---

## 📌 Sobre o Desafio

Implementar uma arquitetura **serverless orientada a eventos** na AWS: um bucket S3 dispara automaticamente uma Lambda Function sempre que um novo arquivo é adicionado. Toda a infraestrutura é criada como código (IaC) via CloudFormation, garantindo reprodutibilidade e eliminando erros de configuração manual.

---

## 🎯 Objetivos de Aprendizagem

- [x] Criar e configurar funções Lambda na AWS
- [x] Integrar Lambda com eventos do Amazon S3
- [x] Provisionar infraestrutura como código com CloudFormation
- [x] Aplicar o princípio de privilégio mínimo em IAM Roles
- [x] Automatizar tarefas de processamento de arquivos serverless
- [x] Documentar processos técnicos de forma clara e estruturada

---

## 🛠️ Tecnologias e Serviços Utilizados

| Serviço | Função no Projeto |
|---|---|
| **AWS CloudFormation** | Orquestração da infraestrutura como código (IaC) |
| **Amazon S3** | Armazenamento de objetos e gatilho de eventos |
| **AWS Lambda** | Computação serverless em resposta aos eventos |
| **IAM** | Gerenciamento de permissões e roles de segurança |
| **CloudWatch Logs** | Monitoramento e logs de execução |
| **YAML / Python** | Template de infraestrutura e lógica da função |

---

## 📚 Conceitos Fundamentais

### O que é AWS Lambda?

O **AWS Lambda** é um serviço de computação **serverless** — você escreve o código, a AWS cuida de tudo o mais: servidores, sistema operacional, escalabilidade, disponibilidade e patches de segurança.

```
Evento ocorre  →  Lambda é invocada  →  Código executa  →  Lambda encerra
  (trigger)        (em milissegundos)    (até 15 min)      (você paga só isso)
```

### Por que Lambda + S3 é uma combinação poderosa?

| Cenário | O que acontece automaticamente |
|---|---|
| Upload de imagem no S3 | Lambda redimensiona e gera thumbnail |
| CSV enviado para bucket | Lambda processa e insere no banco de dados |
| Arquivo de log chegando | Lambda analisa e dispara alertas |
| PDF enviado por cliente | Lambda extrai texto e indexa para busca |
| Vídeo enviado para S3 | Lambda aciona serviço de transcodificação |

---

## 🏗️ Arquitetura da Solução

```
┌─────────────┐     evento      ┌──────────────────┐     resultado    ┌──────────────┐
│             │  ─────────────► │                  │ ───────────────► │              │
│  Amazon S3  │   (PutObject)   │  AWS Lambda Fn   │   (processado)   │  S3 / RDS /  │
│  (Bucket    │                 │  (seu código)    │                  │  SNS / DynamoDB│
│   origem)   │ ◄────────────── │                  │                  │              │
└─────────────┘   permissão     └──────────────────┘                  └──────────────┘
                  via IAM Role         │
                                       │ logs
                                       ▼
                               ┌──────────────────┐
                               │  CloudWatch Logs │
                               └──────────────────┘
```

---

## 🗂️ Estrutura do Repositório

```
📁 repo-lambda-s3-dio/
├── 📄 README.md
├── 📁 src/
│   ├── index.py                     ← Função Lambda base (log de eventos)
│   ├── copiar-arquivo.py            ← Exemplo: cópia entre buckets
│   └── processar-csv.py             ← Exemplo: processamento de CSV
└── 📁 templates/
    └── automation-stack.yaml        ← Stack CloudFormation completa
```

---

## 🛠️ Infraestrutura como Código — CloudFormation

O template abaixo provisiona **todos os recursos necessários** de uma só vez, na ordem correta e com as permissões adequadas:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Automação S3 e Lambda - Projeto DIO'

Resources:

  # 1. Bucket S3 — origem dos eventos
  MeuBucketAutomatizado:
    Type: 'AWS::S3::Bucket'
    Properties:
      BucketName: !Sub 'dio-lambda-s3-project-${AWS::AccountId}'

  # 2. IAM Role — permissão mínima para a Lambda executar e gravar logs
  LambdaExecutionRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: [lambda.amazonaws.com]
            Action: ['sts:AssumeRole']
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole'

  # 3. Função Lambda — código que processa os eventos do S3
  MinhaFuncaoAutomata:
    Type: 'AWS::Lambda::Function'
    Properties:
      Handler: index.handler
      Role: !GetAtt LambdaExecutionRole.Arn
      Runtime: python3.12
      Timeout: 30
      Code:
        ZipFile: |
          import json

          def handler(event, context):
              bucket = event['Records'][0]['s3']['bucket']['name']
              chave  = event['Records'][0]['s3']['object']['key']
              print(f"Arquivo recebido: {chave} no bucket: {bucket}")
              return {
                  'statusCode': 200,
                  'body': json.dumps('Processamento serverless concluído!')
              }

  # 4. Permissão explícita para o S3 invocar a Lambda
  # ⚠️ Sem este recurso, o S3 não consegue chamar a função — erro silencioso comum!
  S3InvokeLambdaPermission:
    Type: 'AWS::Lambda::Permission'
    Properties:
      Action: 'lambda:InvokeFunction'
      FunctionName: !Ref MinhaFuncaoAutomata
      Principal: s3.amazonaws.com
      SourceArn: !GetAtt MeuBucketAutomatizado.Arn
```

> **Por que o recurso `Lambda::Permission` é obrigatório?**
> O S3 e a Lambda são serviços independentes. Mesmo com a IAM Role configurada, o S3 precisa de permissão *explícita* para invocar a função. Sem isso, o gatilho existe no console mas o evento nunca chega à Lambda — um dos erros mais comuns nessa integração.

---

## 💻 Exemplos de Funções Lambda

### Exemplo 1 — Registrar upload no log (base do projeto)

```python
import json

def handler(event, context):
    bucket  = event['Records'][0]['s3']['bucket']['name']
    chave   = event['Records'][0]['s3']['object']['key']
    tamanho = event['Records'][0]['s3']['object']['size']

    print(f"Arquivo recebido: {chave}")
    print(f"Bucket: {bucket}")
    print(f"Tamanho: {tamanho} bytes")

    return {
        'statusCode': 200,
        'body': json.dumps(f'Arquivo {chave} processado com sucesso!')
    }
```

---

### Exemplo 2 — Copiar arquivo para bucket de destino

```python
import boto3
import os

s3 = boto3.client('s3')
BUCKET_DESTINO = os.environ['BUCKET_DESTINO']  # boa prática: usar variável de ambiente

def lambda_handler(event, context):
    bucket_origem = event['Records'][0]['s3']['bucket']['name']
    chave = event['Records'][0]['s3']['object']['key']

    s3.copy_object(
        CopySource={'Bucket': bucket_origem, 'Key': chave},
        Bucket=BUCKET_DESTINO,
        Key=f"processados/{chave}"
    )

    print(f"Arquivo {chave} copiado para {BUCKET_DESTINO}/processados/")
    return {'statusCode': 200, 'body': 'Cópia realizada com sucesso'}
```

---

### Exemplo 3 — Processar CSV e salvar resultado como JSON

```python
import boto3
import csv
import io
import json

s3 = boto3.client('s3')

def lambda_handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    chave  = event['Records'][0]['s3']['object']['key']

    # Baixa e lê o CSV
    response = s3.get_object(Bucket=bucket, Key=chave)
    conteudo = response['Body'].read().decode('utf-8')
    leitor   = csv.DictReader(io.StringIO(conteudo))
    registros = list(leitor)

    print(f"Total de registros processados: {len(registros)}")

    # Salva resultado como JSON no S3
    resultado      = json.dumps({'total': len(registros), 'dados': registros})
    chave_resultado = chave.replace('.csv', '_resultado.json')

    s3.put_object(
        Bucket=bucket,
        Key=f"resultados/{chave_resultado}",
        Body=resultado.encode('utf-8'),
        ContentType='application/json'
    )

    return {'statusCode': 200, 'body': f'{len(registros)} registros processados'}
```

---

## ⚙️ Configurações Importantes da Lambda

| Configuração | Padrão | Máximo | Quando ajustar |
|---|---|---|---|
| **Timeout** | 3 segundos | 15 minutos | Processamentos longos |
| **Memória** | 128 MB | 10.240 MB | Arquivos grandes |
| **Tamanho do pacote** | — | 250 MB (zip) | Dependências externas |
| **Concorrência** | 1.000 | Sob demanda | Alta carga simultânea |

---

## 📊 Monitoramento com CloudWatch

Todo `print()` na função aparece automaticamente nos logs:

```
/aws/lambda/MinhaFuncaoAutomata
  └── 2024/01/15
      └── [$LATEST] abc123...
          ├── START RequestId: xxx
          ├── Arquivo recebido: relatorio.csv no bucket: dio-lambda-s3-project-123456789
          ├── Tamanho: 48320 bytes
          └── END RequestId: xxx  Duration: 234ms  Billed: 300ms
```

| Métrica | O que monitora |
|---|---|
| **Invocations** | Quantas vezes a função foi chamada |
| **Duration** | Tempo de execução (afeta o custo) |
| **Errors** | Falhas na execução |
| **Throttles** | Invocações bloqueadas por limite de concorrência |

---

## 💡 Boas Práticas

### ✅ O que fazer
- Usar **variáveis de ambiente** para configurações (nomes de buckets, endpoints)
- Configurar **Dead Letter Queue (DLQ)** com SQS para capturar falhas
- Definir **timeout adequado** — nunca deixar o padrão de 3s para processos longos
- Adicionar **tratamento de exceções** com `try/except` para erros previsíveis
- Provisionar com **CloudFormation** para garantir reprodutibilidade e auditabilidade
- Aplicar **princípio de privilégio mínimo** nas IAM Roles

### ❌ O que evitar
- Colocar credenciais AWS no código — use **IAM Roles**
- Ignorar o campo **"Billed Duration"** nos logs — afeta diretamente o custo
- Criar **loops infinitos acidentais** (veja seção abaixo)
- Deixar a função com mais memória do que precisa

---

## ⚠️ Armadilha Clássica — Loop Infinito

O erro mais comum ao integrar Lambda com S3:

```
❌ PROBLEMA:
Bucket A → aciona Lambda → Lambda grava no Bucket A → aciona Lambda → Loop infinito 💸

✅ SOLUÇÃO:
Bucket A (origem) → aciona Lambda → Lambda grava no Bucket B (destino)
```

Sempre use **buckets distintos** para origem e destino, ou configure o trigger com **prefixo/sufixo** específicos para que a Lambda não processe os próprios arquivos que gera.

---

## 📝 Insights e Aprendizados

1. **Event-Driven Architecture** — sistemas desacoplados: o S3 não conhece a Lambda, apenas emite eventos. Isso garante escalabilidade e flexibilidade.

2. **Segurança com IAM** — a IAM Role criada segue o princípio de privilégio mínimo: a Lambda tem apenas as permissões que precisa, nada além.

3. **`Lambda::Permission` é obrigatória** — a permissão para o S3 invocar a Lambda deve ser concedida *explicitamente*. Não basta criar o trigger; sem esse recurso, os eventos chegam ao S3 mas nunca executam a função.

4. **IaC garante consistência** — ao tratar infraestrutura como código via CloudFormation, toda a integração entre S3 e Lambda é replicável, auditável e livre de erros manuais de configuração.

---

## 🔗 Recursos Utilizados

- [AWS Lambda — Documentação Oficial](https://docs.aws.amazon.com/pt_br/lambda/latest/dg/welcome.html)
- [Usando Lambda com Amazon S3](https://docs.aws.amazon.com/pt_br/lambda/latest/dg/with-s3.html)
- [S3 Object Lambda com CloudFormation — AWS Docs](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/olap-using-cfn-template.html)
- [GitHub Quick Start — DIO](https://github.com/digitalinnovationone/github-quickstart)

---

## 👨‍💻 Autor

Feito pela Aline durante os estudos na DIO.

**Título para entrega na DIO:** *Desafio: Executando Tarefas Automatizadas com Lambda e S3*

---

> *"Serverless não significa sem servidor — significa sem preocupação com servidor."*