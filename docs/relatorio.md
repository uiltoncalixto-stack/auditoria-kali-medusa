# Relatório Técnico — Auditoria de Autenticação com Kali Linux e Medusa

## 1. Identificação

- **Autor:** [Preencha seu nome]
- **Curso/plataforma:** DIO
- **Projeto:** Auditoria de Segurança com Kali Linux e Medusa
- **Data:** [DD/MM/AAAA]
- **Ambiente:** [Descreva as máquinas virtuais e a rede isolada]

## 2. Resumo

Este relatório documenta uma atividade educacional de auditoria de autenticação realizada em laboratório autorizado. O propósito é estudar riscos associados a senhas frágeis e tentativas automatizadas de login, verificar controles defensivos e propor melhorias.

**Importante:** complete este relatório somente com dados observados durante a execução. Não declare testes, resultados ou vulnerabilidades que não tenham sido efetivamente verificados.

## 3. Objetivos

- Familiarizar-se com Kali Linux e Medusa.
- Compreender os riscos de autenticação fraca.
- Observar os mecanismos de proteção do serviço de laboratório.
- Registrar evidências e recomendar medidas corretivas.

## 4. Escopo e autorização

| Campo | Informação |
|---|---|
| Sistema/serviço autorizado | [Preencher] |
| IP privado ou identificação local | [Preencher] |
| Tipo de laboratório | [VM/rede isolada] |
| Responsável pelo ambiente | [Preencher] |
| Evidência de autorização | [Próprio ambiente/autorização formal] |
| Itens excluídos | Sistemas de terceiros, contas reais e serviços públicos |

Não prossiga se não for possível confirmar a autorização e o isolamento do ambiente.

## 5. Ambiente e ferramentas

| Componente | Versão/configuração observada |
|---|---|
| Kali Linux | [Preencher] |
| Medusa | [Preencher] |
| Hipervisor | [VirtualBox/VMware/outro] |
| Sistema de teste | [Preencher] |
| Rede | [Host-only/rede isolada] |

## 6. Metodologia

1. Preparar as máquinas virtuais e confirmar que a rede está isolada.
2. Definir o serviço de teste, as contas fictícias e os limites da atividade.
3. Registrar as versões das ferramentas e as configurações relevantes.
4. Realizar a avaliação somente no serviço deliberadamente disponibilizado para o laboratório.
5. Observar os logs do serviço e os controles de defesa, como limitação de tentativas e bloqueios.
6. Encerrar a atividade, preservar evidências sem credenciais e restaurar o ambiente, se necessário.

Descreva aqui os procedimentos realmente executados, sem incluir credenciais, tokens ou dados de terceiros.

## 7. Evidências

Adicione capturas de tela em `docs/evidencias/` e faça referência a elas abaixo.

| Evidência | O que demonstra | Arquivo |
|---|---|---|
| 01 | Ambiente Kali Linux iniciado | [arquivo] |
| 02 | Versão das ferramentas | [arquivo] |
| 03 | Configuração do laboratório e isolamento | [arquivo] |
| 04 | Logs/controles observados no serviço de teste | [arquivo] |
| 05 | Encerramento e análise | [arquivo] |

Antes de publicar, revise as imagens para ocultar senhas, nomes de usuário reais, tokens, endereços públicos e quaisquer dados pessoais.

## 8. Resultados observados

Preencha após a prática:

- **Comportamento observado:** [Descrever]
- **Houve limitação de tentativas?** [Sim/Não/Não verificado]
- **Houve bloqueio ou atraso progressivo?** [Descrever]
- **Os eventos foram registrados em log?** [Descrever]
- **Limitações do teste:** [Descrever]

Não invente resultados. Se uma etapa não foi executada, informe “não realizado”.

## 9. Análise e recomendações

Com base apenas nas evidências coletadas, avalie:

- Exigir senhas fortes, longas e exclusivas.
- Habilitar MFA sempre que possível.
- Implementar limitação de tentativas e atrasos progressivos.
- Monitorar padrões anormais e alertar responsáveis.
- Proteger e revisar logs de autenticação.
- Desativar contas padrão e remover serviços desnecessários.
- Testar os controles periodicamente em ambiente autorizado.

## 10. Conclusão

[Escreva um resumo do que foi aprendido, dos controles identificados e das melhorias recomendadas. Relacione a conclusão às evidências reais.]

## 11. Referências

- https://www.kali.org/docs/
- https://github.com/jmk-foofus/medusa
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- https://pages.nist.gov/800-63-3/

---
**Declaração de responsabilidade:** atividade acadêmica realizada exclusivamente em ambiente próprio ou com autorização expressa. Nenhum teste deve ser direcionado a sistemas de terceiros.
