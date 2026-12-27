# Do Alerta à Resposta: prompt para investigar um achado do Amazon GuardDuty

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Origem do achado: [amostra gerada pelo console, com valores fictícios / achado real da minha conta de estudos]
- Recurso afetado: credenciais do usuário root da conta AWS (tipo de recurso: AccessKey)
- Severidade: [valor numérico do console], baixa
- Quando: [data, hora de início e hora de fim], horário de Brasília
- O que o GuardDuty descreve: a credencial do usuário root foi usada para chamar a API [nome da API]. Endereço IP de origem: omitido nesta versão pública.

Quem vai ler sua resposta: o responsável pela conta, profissional experiente em segurança da informação, mas iniciante em AWS. Explique os termos próprios da AWS e dispense conceitos básicos de segurança.

O que eu preciso ao final: decidir se o uso do root foi uma ação legítima minha ou se devo tratar a credencial como comprometida.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- É uma conta individual de estudos, sem produção nem dados de clientes. O maior impacto seria custo indevido e perda de acesso à conta.
- Só eu deveria acessar a conta, pelo console, a partir de [casa / VPN / outro].
- Controles existentes: MFA no root [sim/não]; chaves de acesso do root [existem/não existem]; acesso administrativo separado do root [sim/não]; trilha do CloudTrail [sim/não]; alerta de orçamento [sim/não].
- Ainda não verifiquei: [se o horário e o IP correspondem aos meus acessos; se houve criação de usuários, chaves ou recursos; se há atividade em outras regiões].

Responda sempre nesta ordem, com estes cinco itens numerados:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo o serviço, o log e o campo ou evento em que eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente número de conta, endereço IP, país de origem, chave de acesso, horário, chamada de API ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Não trate severidade baixa como prova de baixo risco: o usuário root tem acesso amplo à conta.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha e se ela pode me deixar sem acesso à conta.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder. Se eu disser que não tenho o dado, siga com a análise nos cinco itens, mantenha a conclusão em aberto e registre a lacuna no item 5.
