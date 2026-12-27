# Do Alerta à Resposta: prompt para investigar um achado do Amazon GuardDuty

> Exercício de estudo. O achado é uma amostra ([SAMPLE]) gerada pelo console do GuardDuty, com valores fictícios. O contexto do ambiente também é fictício. O número da conta foi omitido.

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Execution:Runtime/ReverseShell
- Recurso afetado: cluster do Amazon ECS (Resource type: ECSCluster; Resource role: TARGET), com contêiner em execução na instância EC2 i-99999999
- Severidade: HIGH (alta). O valor numérico não aparece nos dados que eu tenho.
- Quando: 27/12/2026, às 11:59:30 (fuso horário não indicado). Primeira e última ocorrência no mesmo instante, contagem 1.
- Região do achado: us-east-2
- O que o GuardDuty descreve: um processo na instância criou um shell reverso, ou seja, abriu uma conexão de saída que pode dar a alguém de fora o controle de uma linha de comando.
- Detalhes da conexão: TCP, sentido OUTBOUND, porta local 2000, porta remota 25, IP remoto 127.0.0.1, não bloqueada (Blocked: false)
- Detalhes do processo: nome GeneratedFindingProcessName, PID 1234, usuário ec2-user (UID 1000)

Trate o achado como se fosse real para fins de treino, mas aponte os valores que são claramente de preenchimento ou que se contradizem, e não tire conclusões a partir deles.

Quem vai ler sua resposta: a pessoa de plantão em segurança da informação, experiente em resposta a incidentes e Linux, mas iniciante em AWS. Explique os termos próprios da AWS e dispense conceitos básicos de segurança.

O que eu preciso ao final: decidir se isolo a carga de trabalho agora ou se continuo coletando evidências antes de agir.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- O contêiner hospeda uma aplicação web de homologação. Se ele sair do ar, os testes param, mas nenhum cliente é afetado.
- Só a equipe de desenvolvimento acessa o ambiente, pela VPN da empresa. Ninguém deveria abrir um shell a partir do contêiner para fora.
- O GuardDuty Runtime Monitoring está ativo. O CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC.
- O security group libera todo o tráfego de saída, configuração herdada da criação do ambiente.
- Ainda não verifiquei: a linhagem do processo (quem iniciou quem), a origem da imagem do contêiner, se as credenciais das roles da tarefa e da instância foram usadas fora do padrão, se há outros achados para o mesmo recurso, nem se havia teste de segurança autorizado nesse horário.

Responda sempre nesta ordem, com estes cinco itens numerados:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo o serviço, o log e o campo ou evento em que eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de recurso, endereço IP, país de origem, número de conta, horário, nome de processo, comando executado ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo, nem que é teste autorizado, sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Antes de sugerir parar a tarefa, encerrar a instância ou recriar o contêiner, diga qual evidência volátil se perde (memória, processos, conexões, disco temporário) e como preservá-la.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder. Se eu disser que não tenho o dado, siga com a análise nos cinco itens, mantenha a conclusão em aberto e registre a lacuna no item 5.
