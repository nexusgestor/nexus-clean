# Nexus Clean

Programa grátis para Windows que analisa um celular Android pelo cabo USB, aponta apps com comportamento abusivo (propaganda na tela, falsos limpadores e antivírus) e remove só o que você confirmar.

Feito pela equipe do [Nexus Gestor](https://www.nexusgestor.com/nexus-clean), o sistema de gestão para assistência técnica.

## Baixar

Pegue a versão mais recente em **[Releases](../../releases/latest)** e baixe o `NexusClean.exe`. Não precisa instalar: é só abrir.

Guia completo, com o passo a passo e as dúvidas: https://www.nexusgestor.com/nexus-clean

## Aviso do Windows

O Windows pode mostrar "O Windows protegeu o computador", porque o programa ainda não tem assinatura digital paga e é pouco baixado. Clique em **Mais informações** e depois em **Executar assim mesmo**.

Para conferir que o arquivo é o mesmo que publicamos, compare o resultado de

```
certutil -hashfile NexusClean.exe SHA256
```

com o código SHA-256 da versão, que está nas notas de cada release e em https://www.nexusgestor.com/nexus-clean.

## O que ele é e o que não é

- Não é um antivírus. A nota de risco é uma análise de comportamento e pode apontar um app legítimo como suspeito.
- Nada é removido sem a sua confirmação. Apps do sistema e os que você marcar como confiáveis ficam de fora.
- Remover um app apaga os dados dele no celular e não dá para desfazer: confira a lista antes.

## Privacidade

A análise acontece no seu computador. O programa não envia a lista de apps, dados do celular nem dados do cliente para a internet. A única conexão que ele faz é para o site do Nexus, para atualizar o cartão do Nexus exibido no app.

## Contato

Dúvidas e sugestões: https://www.nexusgestor.com
