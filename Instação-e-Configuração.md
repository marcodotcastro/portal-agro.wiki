# Informações Técnicas

## Variáveis de Ambiente

### Servidor de Imagens
- ENV['AWS_ACCESS_KEY_ID']
- ENV['AWS_SECRET_ACCESS_KEY_ID']
- ENV['AWS_REGION']
- ENV['AWS_BUCKET']

## Executando

* Clone o projeto
* Instale o ruby 2.6.6
* Execute os comandos

```
bundle install
rails db:create rails db:migrate rails db:seed 
rails s
```

## Infraestrutura

- [Amazon S3](https://s3.console.aws.amazon.com/s3/buckets/active-storage-portal-agro/?region=us-east-2&tab=overview)
- [Amazon IAM](https://console.aws.amazon.com/iam/home?region=us-east-2#/users)