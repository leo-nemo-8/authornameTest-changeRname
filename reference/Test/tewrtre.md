---
title: tewrtre
deprecated: false
hidden: false
metadata:
  robots: index
---
### Fluxo Completo de Biometria Facial

O processo de Biometria Facial da FaceSign é composto por três etapas principais:

**1. Enrolment (Cadastro)**  Na primeira etapa, o usuário realiza o cadastro biométrico através da captura facial com prova de vida (liveness). Este processo valida que o usuário é uma pessoa real e não uma tentativa de fraude ou spoofing. A captura facial é armazenada de forma segura na plataforma FaceSign para uso posterior.

**2. Validação da Identidade**  Após o enrolment, a FaceSign realiza a validação do usuário em bases públicas como SERPRO (Serviço Federal de Processamento de Dados) ou através de documentoscopia. Este processo garante que os dados biométricos do usuário correspondem aos registros oficiais, validando a autenticidade da identidade.

**3. Match 3D**  Na terceira etapa, o sistema realiza o matching entre a captura facial do usuário e os dados biométricos armazenados, alcançando um nível de confiança de até 99,9999%. Este processo garante que o usuário autenticado é realmente quem diz ser, prevenindo fraudes e garantindo a segurança das transações.

## Autenticação

A autenticação para esta API é realizada através do `accessToken` obtido na API de autenticação (`/api/portal/authenticate`), que deve ser enviado no header `Authorization` com o prefixo `Bearer`. Consulte a página [Autenticar ](https://apifacesign.readme.io/reference/post_api-portal-authenticate)para realizar o processo de criação do token.

## Tabela de Campos para Requisição

| Campo           | Descrição                                                                                                        | Formato | Obrigatório (Sim / Não) |
| --------------- | ---------------------------------------------------------------------------------------------------------------- | ------- | ----------------------- |
| `id_client`     | Identificador único do cliente, encontrado no portal FaceSign.                                                   | string  | Sim                     |
| `document`      | Documento de identificação do usuário (CPF, RG, etc.).                                                           | string  | Sim                     |
| `name`          | Nome completo do usuário ou `null`  .                                                                            | string  | Sim                     |
| `qrcode`        | Define a opção de uso do QR Code: `default` (sem QR Code), `only` (apenas QR Code), `both` (ambas as opções).    | string  | Não                     |
| `redirect_type` | Tipo de redirecionamento após a autenticação: `hook` (webhook) ou `redirect` (redirecionamento HTTP).            | string  | Não                     |
| `url`           | URL para redirecionamento ou webhook após a conclusão do processo. Obrigatória se `redirect_type` for informado. | string  | Não                     |
| `lang`          | Idioma da interface: `pt` (Português), `en` (Inglês), `es` (Espanhol). Padrão: `pt`.                             | string  | Não                     |
| `consentimento parental` | Define a opção de uso: enviar Não ou Sim | string | — |
| `document_CP` | número do CPF do pai ou responsável legal | string | — |

## Tabela de Campos de Retorno

| Campo   | Descrição                                              | Formato |
| ------- | ------------------------------------------------------ | ------- |
| `token` | URL completa de uso único para o processo de Match 3D. | string  |
| `id`    | Identificador único da transação de Match 3D.          | string  |

<br />

## Responses

### 200 - Successful response

```json
{
    "token": "https://app-gcp.facesign.in/selectflow/a7d3b9e2-1f4c-42a9-8d5f-c8e9b2d4f1a6/24748333820?token=5c9e2b1f-3a7d-4e8c-9f2a-b1c3d5e7f9a2&lang=pt",
    "id": "5c9e2b1f-3a7d-4e8c-9f2a-b1c3d5e7f9a2"
}
```