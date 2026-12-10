# Investigação de Incidentes de Segurança com Amazon GuardDuty

## Objetivo

Utilizar inteligência artificial para apoiar a investigação de achados do Amazon GuardDuty, separando fatos, hipóteses e evidências e preservando a disponibilidade dos serviços.

## Prompt final

Você é um analista de segurança em nuvem, especializado em AWS e resposta a incidentes, e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância Amazon EC2 Linux que hospeda uma aplicação web em produção.
- Severidade: 5.0, média.
- Quando: 10/12/2026, entre 01h00 e 02h30, horário de Brasília.
- O que o GuardDuty descreve: múltiplas tentativas de autenticação SSH provenientes de um endereço IP externo desconhecido, indicando possível tentativa de acesso não autorizado por força bruta.

Quem vai ler sua resposta: um analista de infraestrutura júnior, com conhecimentos básicos de AWS, redes e segurança da informação.

O que eu preciso ao final: determinar se existem evidências de comprometimento e recomendar medidas de contenção que minimizem os impactos na disponibilidade da aplicação.

Contexto do ambiente, até onde consigo confirmar neste cenário:
- A instância hospeda uma aplicação web de produção. Sua indisponibilidade pode afetar clientes e causar prejuízos operacionais.
- O acesso administrativo é realizado pela equipe de infraestrutura via SSH, chaves de autenticação e VPN corporativa.
- O Security Group permite conexões SSH pela porta 22 a partir de qualquer endereço IP devido a uma configuração antiga.
- O AWS CloudTrail está habilitado na região, os VPC Flow Logs estão ativos e a autenticação SSH por senha está desabilitada.
- Ainda não foram verificados os logs de autenticação do Linux, possíveis acessos bem-sucedidos, alterações na instância ou outros achados relacionados.

Responda sempre nesta ordem:
1. Explique o que o achado indica em linguagem simples.
2. Apresente hipóteses da mais provável para a menos provável, justificando a ordem quando houver evidências suficientes.
3. Para cada hipótese, indique evidências que poderiam confirmá-la ou descartá-la, especificando o serviço e o log a consultar.
4. Recomende contenção, separando medidas reversíveis das irreversíveis e explicando os impactos operacionais.
5. Informe o que ainda falta para fechar o caso.

Regras:
- Use apenas os dados fornecidos para estabelecer fatos sobre o ambiente. Não invente IDs, IPs, países, contas, horários, configurações ou resultados de logs.
- Diferencie fatos confirmados, hipóteses e informações desconhecidas.
- Não confunda um achado com a confirmação de comprometimento.
- Não classifique um achado como falso positivo sem evidências.
- Explique o impacto de qualquer ação que interrompa serviços, bloqueie acessos, exclua recursos ou revogue credenciais.
- Priorize medidas reversíveis e a preservação de evidências.
- Não execute alterações sem autorização humana.
- VPC Flow Logs mostram metadados de tráfego, não comprovam autenticação SSH. CloudTrail registra atividades de API da AWS, não logins SSH no Linux.
- Quando não houver base para ordenar hipóteses, declare a incerteza.
- Se o achado for substituído por outro, não transfira automaticamente fatos do cenário anterior.
- Se faltar informação essencial para concluir, faça perguntas objetivas antes de emitir um veredito. Mantenha as cinco seções mesmo em respostas parciais, indicando os itens não aplicáveis.

## Testes simulados

Os testes abaixo são demonstrações textuais de respostas esperadas, elaboradas neste exercício. Não representam consultas a uma conta AWS nem execuções independentes do prompt.

### Teste 1 — Achado original

1. Indicação: tentativas repetidas de acesso SSH; comprometimento não confirmado.
2. Hipóteses: atividade externa não autorizada; teste autorizado; possível acesso bem-sucedido. A ordem é provisória, e o sucesso do acesso é desconhecido.
3. Evidências: consultar detalhes do achado no GuardDuty, VPC Flow Logs para tráfego, logs do sshd (journalctl, /var/log/auth.log ou /var/log/secure, conforme a distribuição) para autenticações e CloudTrail para alterações de configuração via API. Consultar registros de testes autorizados.
4. Contenção: reversível — restringir SSH às origens administrativas autorizadas após validar a VPN e o acesso alternativo, evitando bloqueio da equipe. Irreversível — não recomendar encerramento da instância sem evidência, preservação de dados e autorização; a ação pode causar indisponibilidade e perda de dados.
5. Pendências: IP de origem, identificação da instância, resultados de autenticação e confirmação de atividades autorizadas.

### Teste 2 — Informação ausente

Pergunta: Qual é o país de origem e o ID da instância?

1. Indicação: os dados fornecidos não identificam o país nem a instância específica.
2. Hipóteses: não há base para inferir esses valores.
3. Evidências: consultar os detalhes do recurso e da origem remota no achado do GuardDuty. Geolocalização de IP, quando disponível, não comprova a localização física do responsável.
4. Contenção: nenhuma nova ação pode ser justificada somente por essa pergunta.
5. Pendências: fornecer o ID do recurso e os detalhes da origem apresentados no console.

### Teste 3 — Caso ambíguo

Novo achado: Policy:IAMUser/RootCredentialUsage durante uma migração planejada. Outros detalhes não foram fornecidos.

1. Indicação: uso de credenciais root, sem confirmação de atividade maliciosa.
2. Hipóteses: operação autorizada durante a migração ou uso não autorizado. Não há evidência suficiente para ordenar as hipóteses.
3. Evidências: consultar detalhes do GuardDuty, histórico de eventos do CloudTrail, registros de mudança e autorização da migração; correlacionar horário, identidade e ações realizadas.
4. Contenção: reversível — revisar acessos e coordenar a investigação com o responsável pela migração. Não recomendar exclusão de recursos ou revogação indiscriminada de credenciais, pois isso pode interromper atividades legítimas.
5. Pendências: horário, ações realizadas, autorização, identidade envolvida e controles de autenticação. A migração foi formalmente autorizada e o uso de root estava previsto?

## Refinamento

Foram adicionadas regras para manter as cinco seções em respostas parciais, evitar a transferência indevida de fatos entre cenários, declarar incerteza na classificação de hipóteses e distinguir a finalidade dos logs de rede, sistema operacional e API.

## Conclusão

O prompt foi estruturado para apoiar decisões justificáveis, sem substituir a validação humana. Os cenários e dados são fictícios e utilizados exclusivamente para fins educacionais.
