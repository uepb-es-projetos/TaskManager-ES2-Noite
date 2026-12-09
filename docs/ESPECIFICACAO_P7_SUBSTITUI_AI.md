# Especificação Técnica — P7: Substitui-AI (Equipe E3)

- **Instituição:** Universidade Estadual da Paraíba (UEPB) — Campus VII
- **Disciplina:** Engenharia de Software II (Turma da Noite)
- **Professora:** Rebeca Barbosa Lourenço
- **Tema Geral:** Tecnologia para conectar pessoas a oportunidades de trabalho
- **Data / Versão:** 24/11/2026
- **Equipe:** Equipe E3 — Substitui-AI
- **Integrantes:**
  - Roseane Nunes (PO / Fullstack)
  - Marcos Antonio (UX / Frontend)
  - Raniere Rangel (Qualidade / QA)
  - Glauco Antonio (Requisitos / Backend)
  - Miguel Lopes (Documentação / Fullstack)

## 1. Contexto e Público-Alvo

- **Contexto escolhido:** Plataforma que conecta professores da educação básica que precisam de substitutos em curto prazo a estudantes de licenciatura (incluindo oportunidades de estágio obrigatório), com foco inicial nos cursos de Matemática e Física no entorno da UEPB Campus VII (Patos-PB).
- **Recorte do problema:** Dificuldade de professores da educação básica em encontrar substitutos qualificados rapidamente e de estudantes de licenciatura em localizar oportunidades de atuação docente e estágio sem depender apenas de indicações informais.
- **Público envolvido:** Professores da educação básica (escolas públicas, privadas, reforço e cursos) e estudantes de licenciatura (inicialmente Matemática e Física).

## 2. Links do Projeto

- **Matriz de Riscos (P7):** [https://uepb-es-projetos.github.io/TaskManager-ES2-Noite/?equipe=P7](https://uepb-es-projetos.github.io/TaskManager-ES2-Noite/?equipe=P7)
- **Quadro GitHub Projects:** [Quadro da Equipe E3 (GitHub Projects)](https://github.com/users/1Grauco1/projects/3)
- **Protótipo (Figma):** [Protótipo Substitui-AI](https://www.figma.com/design/CNmKNmcfwlwxQ50lQP8b4c/Substitui-AI?node-id=42-28&t=08CV1vjdtzH1Z4c8-0)
- **Anexos da Investigação (Planilha 1 — Alunos):** [Planilha de Respostas 1](https://docs.google.com/spreadsheets/d/1vh5Z59_sEb0eLqtvae5d4BjOcmkQ_xnuripAbufncAI/edit?usp=sharing)
- **Anexos da Investigação (Planilha 2 — Professores):** [Planilha de Respostas 2](https://docs.google.com/spreadsheets/d/1zkAAdSBe0LVEbfB3hBM00w3EwLigl6xNTaCmSHJ9cL4/edit?usp=sharing)

## 3. Product Backlog (BL01–BL13)

| ID | Item do Backlog | Prioridade | Status |
| :--- | :--- | :---: | :---: |
| BL01 | Como professor, quero publicar uma solicitação de substituição (disciplina, turma, data, horário, local e valor) para encontrar um substituto. | Alta | A fazer |
| BL02 | Como estudante de licenciatura, quero criar meu perfil (curso, período, disciplinas, disponibilidade e valor por aula) para ser encontrado por professores. | Alta | A fazer |
| BL03 | Como estudante, quero ver e me candidatar a solicitações compatíveis com minha área e disponibilidade. | Alta | A fazer |
| BL04 | Como professor, quero comparar os candidatos de uma solicitação e confirmar o substituto escolhido. | Alta | A fazer |
| BL05 | Como professor, quero ver a formação verificada e as avaliações de cada candidato para ter confiança na escolha. | Média | A fazer |
| BL06 | Como estudante de licenciatura, quero encontrar oportunidades de estágio obrigatório em escolas da região. | Baixa | A fazer |
| BL07 | Como professor ou escola, quero assinar o plano Premium para publicar vagas ilimitadas e destacar minhas solicitações. | Média | A fazer |
| BL08 | Como estudante, quero contratar o destaque do meu perfil no plano Premium para aumentar minha visibilidade. | Média | A fazer |
| BL09 | Como administrador, quero calcular e visualizar a comissão de 10% sobre cada substituição concluída. | Média | A fazer |
| BL10 | Como usuário, quero pagar assinaturas e comissões por meio do gateway de pagamento integrado. | Média | A fazer |
| BL11 | Como professor ou estudante, quero receber notificações no sistema sobre novas vagas compatíveis e mudanças de candidatura. | Média | A fazer |
| BL12 | Como administrador, quero revisar e aprovar comprovantes de vínculo acadêmico em um painel administrativo. | Alta | A fazer |
| BL13 | Como usuário, quero que meus pagamentos sejam processados pelo gateway, sem que o sistema armazene dados do meu cartão. | Alta | A fazer |

## 4. Evidências da Investigação

- **Instrumento:** Dois questionários aplicados com licenciandos (principalmente Física e Matemática da UEPB — 4 respostas) e professores da rede pública e particular (14 respostas).
- **Achados principais:** 75% dos alunos relataram dificuldade em encontrar oportunidades de docência; 53,3% dos professores apontaram dificuldades, sendo 64% relacionadas à falta de candidatos, dependendo hoje majoritariamente de indicação.

## 5. Requisitos Funcionais e Não Funcionais

- **Requisitos Funcionais:** `RF01` (publicação de solicitações), `RF02` (perfil profissional do estudante), `RF03` (candidatura a oportunidades compatíveis), `RF04` (comparação e confirmação do substituto), `RF05` (formação verificada e avaliações), `RF06` (módulo de estágio obrigatório), `RF07` (plano gratuito e Premium), `RF08` (destaque Premium), `RF09` (comissão de 10%), `RF10` (gateway de pagamento sem dados de cartão), `RF11` (notificações internas), `RF12` (painel administrativo para comprovantes e planos).
- **Requisitos Não Funcionais:** `RNF01` (autenticidade do vínculo acadêmico), `RNF02` (usabilidade/responsividade), `RNF03` (desempenho até 3s), `RNF04` (privacidade / LGPD), `RNF05` (disponibilidade mínima de 99%), `RNF06` (segurança de pagamento via gateway parceiro).

## 6. Responsabilidades na Unidade 2

| Integrante | Papel (Unidade 1) | Função (Unidade 2) |
| :--- | :--- | :--- |
| Roseane Nunes | PO | Fullstack |
| Marcos Antonio | UX | Frontend |
| Raniere Rangel | Qualidade | QA |
| Glauco Antonio | Requisitos | Backend |
| Miguel Lopes | Documentação | Fullstack |

## 7. Modelo de Negócio (BMC)

- **Segmentos:** Professores e escolas (Premium) e estudantes de licenciatura da UEPB; escolas e secretarias atuam como parceiras institucionais.
- **Proposta de Valor:** Canal único com perfis verificados, referência de valores e histórico de avaliações, reduzindo o tempo para encontrar substitutos e ampliando o acesso dos estudantes.
- **Receita e Custos:** Assinatura Premium (publicações ilimitadas e destaque) e comissão de 10% sobre substituições concluídas; custos fixos (hospedagem, domínio, equipe) e variáveis (taxas do gateway, e-mails e suporte).

## 8. Riscos Mapeados na Especificação (R01–R10)

1. **R01:** Baixa aceitação do sistema por escolas públicas e secretarias (`PO + Frontend`).
2. **R02:** Cobrança de taxa desmotivar os usuários (`PO + Backend`).
3. **R03:** Usuários combinarem pagamento por fora da plataforma (`PO + Backend`).
4. **R04:** Vazamento de dados pessoais em API de pagamento e cadastros (`Backend + QA`).
5. **R05:** Concorrência com grupos de WhatsApp (`PO + Frontend`).
6. **R06:** Baixa retenção de usuários (`PO + Frontend`).
7. **R07:** Problemas de comunicação entre suporte e usuário (`QA + Documentação`).
8. **R08:** Fraude no comprovante de vínculo acadêmico / selo de formação (`Backend + QA`).
9. **R09:** Passivo jurídico/trabalhista pela intermediação (`PO + Backend`).
10. **R10:** Baixa oferta de estudantes substitutos qualificados (`PO + Frontend`).
