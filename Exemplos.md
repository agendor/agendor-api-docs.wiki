## Autenticação - Buscando o Token (também pode ser encontrado em Menu > Integrações)

```json
curl https://api.agendor.com.br/v1/auth/token -u "teste@agendor.com.br:agendor_2014"

{"token":"f23cc874-d25b-4992-b396-8206e2261202"}
```

## Pessoa - Buscar por e-mail

```json
curl https://api.agendor.com.br/v1/people?q=tulio@agendor.com.br -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202"

[{"personId":1607898,"customer":{"reference":{},"plan":{},"userOwner":{"userId":8731,"name":"José"},"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":["tulio@agendor.com.br"],"social":{"facebook":null,"twitter":null,"skype":null,"msn":null,"linkedIn":null}},"user":{"userId":8731,"name":"José"},"organization":null,"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":["tulio@agendor.com.br"],"social":{"facebook":null,"twitter":null,"skype":null,"msn":null,"linkedIn":null},"address":{},"userOwner":{"userId":8731,"name":"José"},"name":"Túlio Monte Azul","role":null,"createTime":"2015-06-09T17:39:14.000Z","ranking":0,"cpf":null}]
```

## Pessoa - Buscar por telefone

```json
curl "https://api.agendor.com.br/v1/people?q=1132808090" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202"

[{"personId":653106,"customer":{"reference":{},"plan":{},"userOwner":null,"phones":[{"number":"(11) 3280-8090","type":"work"},{"number":"(11) 98055-9999","type":"mobile"},{"number":null,"type":"fax"}],"emails":["leadteste@rdstation.com.br"],"social":{"facebook":null,"twitter":null,"skype":null,"msn":null,"linkedIn":null}},"user":{"userId":8731,"name":"José"},"organization":null,"phones":[{"number":"(11) 3280-8090","type":"work"},{"number":"(11) 98055-9999","type":"mobile"},{"number":null,"type":"fax"}],"emails":["leadteste@rdstation.com.br"],"social":{"facebook":null,"twitter":null,"skype":null,"msn":null,"linkedIn":null},"address":{},"userOwner":null,"name":"Lead teste","role":"Gerente de Marketing","createTime":"2014-07-28T18:01:21.000Z","ranking":0,"cpf":null}]
```

## Pessoa - Buscar por celular e exibindo o JSON formatado

```json
curl "https://api.agendor.com.br/v1/people?q=11980559999&pretty=true" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202"

[
  {
    "personId": 653106,
    "customer": {
      "reference": {},
      "plan": {},
      "userOwner": null,
      "phones": [
        {
          "number": "(11) 3280-8090",
          "type": "work"
        },
        {
          "number": "(11) 98055-9999",
          "type": "mobile"
        },
        {
          "number": null,
          "type": "fax"
        }
      ],
      "emails": [
          "leadteste@rdstation.com.br"
      ],
      "social": {
          "facebook": null,
          "twitter": null,
          "skype": null,
          "msn": null,
          "linkedIn": null
      }
    },
    "user": {
      "userId": 8731,
      "name": "José"
    },
    "organization": null,
    "phones": [
      {
        "number": "(11) 3280-8090",
        "type": "work"
      },
      {
        "number": "(11) 98055-9999",
        "type": "mobile"
      },
      {
        "number": null,
        "type": "fax"
      }
    ],
    "emails": [
      "leadteste@rdstation.com.br"
    ],
    "social": {
      "facebook": null,
      "twitter": null,
      "skype": null,
      "msn": null,
      "linkedIn": null
    },
    "address": {},
    "userOwner": null,
    "name": "Lead teste",
    "role": "Gerente de Marketing",
    "createTime": "2014-07-28T18:01:21.000Z",
    "ranking": 0,
    "cpf": null
  }
]
```


## Tarefa - Criar tarefa para uma pessoa

```json
curl "https://api.agendor.com.br/v1/tasks" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202" -X POST -d "person=653106" -d "text=Retornar contato" -d "dueDate=2015-09-09T15:40:00.000Z" -d "assignedUsers=[8731]"

{"taskId":5624261,"deal":{"dealId":null,"name":null},"organization":{"organizationId":null,"name":null},"person":{"personId":653106,"name":"Lead teste"},"user":{"userId":8731,"name":"José"},"text":"Retornar contato","dueDate":"2015-09-09T18:40:00.000Z","createTime":"2015-09-09T21:42:29.000Z","done":null,"doneTime":null,"doneUser":{"dealId":null,"name":null}}
```

## Empresa - Buscar por nome

```json
curl https://api.agendor.com.br/v1/organizations?q=Acme -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202"

[{"organizationId":2639132,"customer":{"legalName":null,"logo":null,"createTime":"2015-08-04T02:22:35.000Z","reference":{},"plan":{},"userOwner":{"userId":8731,"name":"José"},"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[null],"social":{"facebook":null,"twitter":null,"skype":null,"linkedIn":null}},"user":{"userId":8731},"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[null],"social":{"facebook":null,"twitter":null,"skype":null,"linkedIn":null},"address":{"postalCode":null,"country":"Brasil","state":null,"city":null,"district":null,"streetName":null,"streetNumber":null,"additionalInfo":null},"userOwner":{"userId":8731,"name":"José"},"nickname":"Acme","legalName":null,"cnpj":null,"description":null,"website":null,"createTime":"2015-08-04T02:22:35.000Z","ranking":0}]
```

## Empresa - Criar uma empresa

```json
curl "https://api.agendor.com.br/v1/organizations" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202" -X POST -d "nickname=Acme2"

{"organizationId":2859324,"customer":{"legalName":null,"logo":null,"createTime":"2015-09-09T21:45:10.000Z","reference":{},"plan":{},"userOwner":null,"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[null],"social":{"facebook":null,"twitter":null,"skype":null,"linkedIn":null}},"user":{"userId":8731},"phones":[{"number":null,"type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[null],"social":{"facebook":null,"twitter":null,"skype":null,"linkedIn":null},"address":{"postalCode":null,"country":"Brasil","state":null,"city":null,"district":null,"streetName":null,"streetNumber":null,"additionalInfo":null},"userOwner":null,"nickname":"Acme2","legalName":null,"cnpj":null,"description":null,"website":null,"createTime":"2015-09-09T21:45:10.000Z","ranking":0}
```


## Pessoa - Criar uma pessoa com telefone para a empresa recém criada 

```json
curl "https://api.agendor.com.br/v1/people" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202" -X POST -H "Content-type: application/json" -d "{ \"organization\": 2859324, \"name\":\"John\", \"phones\":[{\"number\": \"(11) 99999-5555\", \"type\": \"work\"}]}"

{"personId":2557853,"customer":{"reference":{},"plan":{},"userOwner":null,"phones":[{"number":"(11) 99999-5555","type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[],"social":{}},"user":{"userId":8731,"name":"José"},"organization":{"organizationId":2859324,"nickname":"Acme2"},"phones":[{"number":"(11) 99999-5555","type":"work"},{"number":null,"type":"mobile"},{"number":null,"type":"fax"}],"emails":[],"social":{},"address":{},"userOwner":null,"name":"John","role":null,"createTime":"2015-09-09T21:50:37.000Z","ranking":null,"cpf":null}
```

## Negócio - Criar negócio associado a empresa recém criada

```json
curl "https://api.agendor.com.br/v1/deals" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202" -X POST -d "title=Atendimento Prestus – Tel: XXXX" -d "organization=2859324"

{"dealId":864844,"organization":{"organizationId":2859324,"name":"Acme2"},"person":{},"user":{"userId":8731,"name":"José"},"dealStage":{"dealStageId":null,"name":null},"dealStatus":{"dealStatusId":1,"name":"Em andamento"},"userOwner":null,"title":"Atendimento Prestus – Tel: XXXX","description":null,"startTime":null,"endTime":null,"createTime":"2015-09-09T21:53:36.000Z","ranking":null,"value":null,"allowedUsers":{"userId":8731,"name":"José"}}
```

## Tarefa - Criar tarefa para um negócio

```json
curl "https://api.agendor.com.br/v1/tasks" -H "Authorization: Token f23cc874-d25b-4992-b396-8206e2261202" -X POST -d "deal=864844" -d "text=Retornar contato" -d "dueDate=2015-09-09T15:40:00.000Z" -d "assignedUsers=[8731]"

{"taskId":5624261,"deal":{"dealId":null,"name":null},"organization":{"organizationId":null,"name":null},"person":{"personId":653106,"name":"Lead teste"},"user":{"userId":8731,"name":"José"},"text":"Retornar contato","dueDate":"2015-09-09T18:40:00.000Z","createTime":"2015-09-09T21:42:29.000Z","done":null,"doneTime":null,"doneUser":{"dealId":null,"name":null}}
```

*Detalhe: Na criação de tarefa, pode passar a data com o timezone BRT (-03:00) apesar de no retorno ela ser exibida em UTC.*