# Auditoria de Segurança com Kali Linux e Medusa

Projeto prático de estudo sobre auditoria de autenticação em ambiente controlado, utilizando Kali Linux e a ferramenta Medusa. O objetivo é compreender riscos relacionados a senhas fracas, observar mecanismos de proteção e documentar recomendações de segurança.

> **Uso autorizado בלבד:** execute os testes somente em laboratório próprio, máquinas virtuais isoladas ou sistemas para os quais você tenha autorização expressa. Não utilize este material para tentar acessar contas, redes ou serviços de terceiros.

## Objetivos

- Conhecer o ambiente Kali Linux e identificar a versão das ferramentas utilizadas.
- Entender, em nível educacional, como funciona a auditoria de autenticação com Medusa.
- Preparar um laboratório isolado e definir seu escopo antes de qualquer teste.
- Registrar evidências, resultados e limitações de forma responsável.
- Recomendar medidas para reduzir tentativas automatizadas de autenticação.

## Escopo e regras do laboratório

Antes de iniciar, registre:

| Item | Preenchimento |
|---|---|
| Responsável pelo teste | [Seu nome] |
| Data da atividade | [DD/MM/AAAA] |
| Ambiente autorizado | [Máquina virtual/laboratório] |
| Sistema/serviço avaliado | [Nome e versão] |
| Endereço do laboratório | [IP privado/local] |
| Autorização | [Próprio laboratório ou autorização formal] |
| Fora do escopo | Sistemas públicos, contas reais e serviços de terceiros |

Utilize uma rede virtual isolada (host-only ou equivalente), contas fictícias e dados de teste. Não inclua senhas reais, tokens, endereços públicos ou dados pessoais nas evidências.

## Ferramentas

- **Kali Linux:** distribuição Linux voltada a testes de segurança e auditoria.
- **Medusa:** ferramenta de auditoria de autenticação que permite avaliar a resistência de serviços a tentativas automatizadas de login.
- **Máquina virtual de laboratório:** ambiente controlado e descartável para os exercícios.

Registre as versões efetivamente utilizadas na seção de evidências. Não presuma que uma ferramenta esteja instalada ou atualizada.

## Etapas do projeto

1. **Preparação:** atualizar o laboratório, identificar as ferramentas e confirmar o isolamento da rede.
2. **Autorização e escopo:** documentar o alvo de laboratório e os limites permitidos.
3. **Reconhecimento controlado:** identificar somente os serviços disponibilizados intencionalmente no laboratório.
4. **Auditoria:** realizar a atividade didática de autenticação exclusivamente no serviço de teste autorizado, com contas fictícias e limites conservadores.
5. **Observação:** acompanhar logs, bloqueios, alertas e comportamento de limitação de tentativas.
6. **Análise:** avaliar se existem controles contra tentativas repetidas e quais melhorias são necessárias.
7. **Relatório:** registrar resultados reais, evidências sem segredos e recomendações.

## Controles de segurança a verificar

- Política de senhas fortes e exclusivas.
- Autenticação multifator (MFA), quando disponível.
- Limitação de tentativas e atraso progressivo.
- Bloqueio temporário ou proteção contra automação, com cuidado para evitar negação de serviço.
- Monitoramento, alertas e registros de autenticação.
- Desativação de contas padrão e remoção de serviços desnecessários.

## Resultados

Os resultados ainda devem ser preenchidos após a execução prática. Não foram presumidos resultados nem realizadas medições neste repositório.

Consulte [Relatório técnico](docs/relatorio.md) para preencher metodologia, resultados, limitações e conclusão. As imagens e capturas de tela devem ser adicionadas em `docs/evidencias/`, sem informações sensíveis.

## Estrutura

```text
auditoria-kali-medusa/
├── README.md
└── docs/
    ├── relatorio.md
    └── evidencias/
        └── README.md
```

## Conclusão

A auditoria de autenticação ajuda a identificar fragilidades e a melhorar a proteção de serviços. O valor do exercício está em executar testes autorizados, observar evidências verificáveis e propor correções, sempre respeitando os limites do laboratório.

## Referências

- [Kali Linux – documentação oficial](https://www.kali.org/docs/)
- [Medusa – repositório do projeto](https://github.com/jmk-foofus/medusa)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [NIST – Digital Identity Guidelines](https://pages.nist.gov/800-63-3/)
