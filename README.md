# ClinicaVet - Sistema de Gestão para Clínica Veterinária

Solução desenvolvida em **OutSystems 11** (Reactive Web App) como teste de desenvolvimento. Entrega o **MVP** pedido: cadastro de tutores e pacientes, agendamento, prontuário eletrônico, imagens médicas e controle de acesso por perfil.

**Autor:** Carlos Alexandre

---

## 1. Funcionalidades do MVP

| Requisito | O que foi entregue |
|---|---|
| Cadastro de pacientes e tutores | CRUD com busca, filtro por status (ativo/inativo), paginação e inativação lógica |
| Agendamento de consultas | Agenda por dia e profissional, com bloqueio de conflito de horário e fluxo de status |
| Prontuário eletrônico | Atendimento por agendamento, com histórico no paciente e modo somente leitura |
| Integração de imagens | Upload e galeria de radiografias, ultrassons e exames (JPG, PNG ou PDF, até 5 MB) |
| Segurança, privacidade e perfis | Login, 3 perfis, telas e actions protegidas por role |

---

## 2. Arquitetura

A solução segue o padrão de camadas do OutSystems (Architecture Canvas), dividida em 4 módulos:

| Módulo | Tipo | Responsabilidade |
|---|---|---|
| `ClinicaVet_CS` | Service | Entities, static entities, roles e Site Properties |
| `ClinicaVet_BL` | Service | Server Actions com as regras de negócio |
| `ClinicaVet_CW` | Reactive Web App | Web Blocks reutilizáveis (sem regra de negócio) |
| `ClinicaVet_Web` | Reactive Web App | Telas, que consomem os blocos do CW e as actions do BL |

**Dependências:**

```
ClinicaVet_Web ──> ClinicaVet_BL ──> ClinicaVet_CS
      └──────────> ClinicaVet_CW ──> ClinicaVet_CS
      └──────────────────────────> ClinicaVet_CS
```

- O `CS` não depende de ninguém.
- Os blocos do `CW` só mostram dados e avisam a tela por **Events**. Quem chama o BL e navega é a tela.
- Toda regra de negócio fica no `BL`.

---

## 3. Modelo de dados

**Entities:** `Tutor`, `Paciente`, `Profissional`, `Agendamento`, `Atendimento`, `ImagemMedica`

**Static Entities:** `Especie`, `Sexo`, `StatusAgendamento`, `TipoServico` (com `DuracaoMin`), `TipoImagem`

**Relacionamentos (1:N):**

- Tutor → Paciente
- Especie, Sexo → Paciente
- Paciente, Profissional, TipoServico, StatusAgendamento → Agendamento
- Paciente, Profissional, Agendamento → Atendimento
- Atendimento, TipoImagem → ImagemMedica

Todas as chaves estrangeiras usam **Delete Rule = Protect**. Tutores, pacientes e profissionais não são apagados: usam o campo `Ativo` (exclusão lógica).

**Site Properties (CS):** `ExtensoesPermitidas` (`jpg,jpeg,png,pdf`) e `MaxTamanhoArquivoBytes` (`5242880`).

---

## 4. Perfis de acesso

| Perfil | Tutores e Pacientes | Agenda | Prontuário e imagens |
|---|---|---|---|
| **Admin** | Sim | Sim | Sim |
| **Veterinario** | Sim | Sim | Sim |
| **Recepcionista** | Sim | Sim | **Não** |

A proteção do prontuário existe em duas camadas:
1. A tela `AtendimentoDetalhe` só aceita Admin e Veterinário.
2. As actions de atendimento e de imagem validam o perfil no servidor.

Os usuários são criados na aplicação **Users** da plataforma e recebem as roles lá.

---

## 5. Regras de negócio principais

- **Agenda:** não permite horário sobreposto para o mesmo profissional (agendamentos cancelados não contam) nem agendamento novo em data passada. O horário final é calculado pela duração do tipo de serviço.
- **Status do agendamento:** Agendado → Confirmado → Em atendimento → Concluído. Também pode ser Cancelado ou Faltou. Concluído, Cancelado e Faltou são finais.
- **Prontuário:** abrir o atendimento só cria um rascunho. O status vira "Em atendimento" no primeiro **Salvar**. Para concluir, o diagnóstico é obrigatório. Atendimentos concluídos ficam somente leitura.
- **Tutor e paciente:** não é possível inativar um tutor com pacientes ativos, nem manter um paciente ativo com o tutor inativo. O CPF é validado e não pode se repetir.
- **Imagens:** só JPG, PNG e PDF, até 5 MB. O tipo do arquivo é definido no servidor. Não é possível excluir imagens de um atendimento concluído.

---

## 6. Estrutura do repositório

```
/
├── README.md
├── ClinicaVet_CS/        módulo Core Service (.oml)
├── ClinicaVet_BL/        módulo Business Logic (.oml)
├── ClinicaVet_CW/        módulo Core Widgets (.oml)
├── ClinicaVet_Web/       módulo End-user (.oml)
└── docs/
    ├── prints/                          telas da aplicação
    ├── ClinicaVet_Modelo_Dados.xlsx     modelo de dados
    └── ClinicaVet_Dados_OutSystems.xlsx dados de exemplo
```

**Organização interna dos módulos:**

- **CS:** `Data` (entities, static entities, Site Properties) e `Roles`.
- **BL:** actions por assunto: `Tutor_*`, `Paciente_*`, `Agendamento_*`, `Atendimento_*`, `Imagem_*` e `Seguranca_PodeAcessarProntuario`.
- **CW:** UI Flows `Forms` (`TutorForm`, `PacienteForm`, `AtendimentoForm`, `UploadImagem`, `GaleriaImagens`) e `Agenda` (`AgendaDia`, `AgendamentoForm`, `StatusBadge`).
- **Web:** telas `Login`, `Agenda` (tela inicial), `Tutores`, `TutorDetalhe`, `Pacientes`, `PacienteDetalhe` e `AtendimentoDetalhe`.

---

## 7. Como executar

1. Instale o **Service Studio 11** e tenha um ambiente OutSystems 11 (pode ser o pessoal).
2. Abra e publique os módulos **nesta ordem**: `ClinicaVet_CS`, `ClinicaVet_BL`, `ClinicaVet_CW` e `ClinicaVet_Web`. Se houver dependências pendentes, use **Manage Dependencies > Refresh > Apply** e publique de novo.
3. Importe os dados de exemplo (`docs/ClinicaVet_Dados_OutSystems.xlsx`) para as entities correspondentes, **depois** de criar as static entities.
4. Na aplicação **Users** do ambiente, crie usuários e atribua as roles `Admin`, `Veterinario` ou `Recepcionista`.
5. Acesse `https://<seu-ambiente>/ClinicaVet_Web` e entre com um dos usuários.

**Observação:** os dados de exemplo não trazem o conteúdo das imagens médicas. Os registros de `ImagemMedica` importados aparecem na galeria sem arquivo.

---

## 8. Uso de IA

A IA (**Claude**, da Anthropic) foi usada, como o teste permite, para:

- planejar a arquitetura em módulos e dividir o trabalho nos 3 sprints;
- propor o modelo de dados e gerar os dados de exemplo;
- redigir este README.

---

## 9. Decisões e limitações

- A **Agenda** é a tela inicial. Não há Home nem tela de gestão de usuários: a gestão de usuários e perfis usa a aplicação **Users** da plataforma.
- O módulo `CW` é um Reactive Web App (e não uma Library), porque precisa consumir as entities do `CS`.
- As Site Properties só são lidas no servidor. O limite de 5 MB é repetido no navegador apenas para dar resposta rápida ao usuário. A validação que vale é a do servidor.
- **PDFs** aparecem na galeria como ícone com o nome do arquivo, sem download.
- O tamanho do arquivo é medido no navegador e enviado à action, porque o servidor não tem função nativa para medir um Binary Data.

