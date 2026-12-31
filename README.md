# Giovani Felippe Rodrigues

**Desenvolvedor backend Python · integrações, automação e IA aplicada**
Limeira, SP · [LinkedIn](https://www.linkedin.com/in/giovani-felippe-rodrigues-3031b949)

## Quem sou
Há mais de duas décadas trabalho com tecnologia, a maior parte delas na empresa da minha família (indústria de ferramentaria), onde sou responsável pela área de TI. Implantei um ERP e construí, em Python e PostgreSQL, automações e integrações que rodam em produção. Hoje também desenvolvo produtos próprios (um SaaS e uma plataforma de eventos e cursos com pagamentos) e estou concentrando minha carreira em **backend Python e IA aplicada**.

## Projetos públicos
| Projeto | O que é | Tecnologias |
|---|---|---|
| [**nfe-local**](https://github.com/Giovani-fr/nfe-local) | Visualizador, validador e analisador fiscal **local** de NF-e, NFC-e e NFS-e (Padrão Nacional). Valida chave de acesso, CNPJ (inclusive o alfanumérico) e totais; gera DANFE e DANFSe e planilhas; e **busca automaticamente as notas do CNPJ** na SEFAZ (NF-e) e no ADN Nacional (NFS-e, emitidas e tomadas) com certificado A1, cursor por NSU, repetição em falhas de conexão e proteção contra bloqueio. Interface web, API REST e linha de comando; XMLs e certificado ficam no computador do usuário. Mais de 440 testes com dados sintéticos e buscas validadas em uso real nos dois serviços. README com a seção "Como usei IA". | Python, FastAPI, lxml (anti-XXE), Pydantic v2, SQLite, mTLS, pytest, ruff, GitHub Actions |
| [**Fanout**](https://github.com/Giovani-fr/Fanout) | Publicador de vídeos **self-hosted** para YouTube, Instagram Reels, TikTok, Threads e Facebook Page: o vídeo é enviado uma vez, a legenda se ajusta aos limites de cada rede e a publicação ou o agendamento passam por filas. Integra as APIs oficiais com OAuth e tokens cifrados (AES-256-GCM). YouTube, Instagram, Threads e Facebook (Reels) validados de ponta a ponta; no TikTok, o app está aprovado em produção no modo rascunho e a publicação direta está em auditoria. 206 testes automatizados com CI, Docker Compose, README em inglês e português com a seção "Como usei IA". Licença MIT. | TypeScript, Next.js, PostgreSQL, Prisma, Redis, BullMQ, Docker, Caddy, GitHub Actions |
| [**transcritor-local**](https://github.com/Giovani-fr/transcritor-local) | Transcrição de áudio, vídeo, YouTube e reuniões **100% local**, sem API, sem assinatura e sem custo. Interface web em português com três funções (arquivo, YouTube e gravação ao vivo), progresso em tempo real, instalador de dois cliques, CI e benchmark documentado. O README informa com honestidade o que foi testado em hardware real e o que ainda é limitação. Licença MIT, README em português e inglês. | Python, FastAPI, faster-whisper (Whisper), SSE, yt-dlp, HTML/CSS/JS, pytest, GitHub Actions |
| [**voz-local**](https://github.com/Giovani-fr/voz-local) | Estúdio web **100% local** de síntese e clonagem de voz em português do Brasil, feito para rodar em uma GPU de entrada (RTX 3050 Laptop, **4 GB de VRAM**), sem API e sem assinatura. Compara três modelos (Qwen3-TTS, Chatterbox e Kokoro) com benchmark medido e audição cega, e audita as licenças de uso comercial (a única opção não comercial fica isolada e sinalizada na interface). Tem dicionário fonético pt-BR, recorte do fim das frases guiado pelos tempos por palavra do Whisper (a mesma base do transcritor-local), regeneração de um único bloco sem refazer o roteiro e mixagem em 3 trilhas estéreo (voz, música e tons binaurais ou isocrônicos gerados por DSP, com fase contínua e validados por FFT). Amostras de voz e áudios gerados nunca vão para o Git. 19 testes com áudio sintético, CI e seção "Como usei IA". Licença MIT, README em português e inglês. | Python, PyTorch (CUDA), Qwen3-TTS, faster-whisper, FastAPI, SSE, NumPy, pytest, GitHub Actions |

O **transcritor-local** e o **voz-local** formam uma pequena suíte de IA local: os dois rodam na mesma GPU de 4 GB, sem enviar áudio para a nuvem, e a clonagem do segundo usa a mesma base de transcrição (faster-whisper) para alinhar a voz.

## Projetos em produção
Os códigos são privados. Cada projeto terá um estudo de caso em texto.

| Projeto | O que faz | Tecnologias |
|---|---|---|
| **Automação fiscal e BI sobre um ERP** | Captura e triagem de notas fiscais por e-mail; conector com a API nacional de NFS-e (certificado digital, consulta incremental, conciliação automática com contas a pagar); camada de BI sobre um banco de cerca de 950 tabelas, com engenharia reversa sem documentação. O [nfe-local](https://github.com/Giovani-fr/nfe-local) é a versão pública e didática dessa parte de integração fiscal, com dados sintéticos | Python, Flask, PostgreSQL, SQLAlchemy, Redis, APScheduler, Sentry |
| **Concilia (SaaS multi-cliente)** | No ar, ainda sem clientes pagantes. Relatórios de horas e materiais, faturamento com prazos de recebimento e geração de PDF; assinatura mensal com Mercado Pago (webhooks, conciliação periódica, reembolso), com as integrações de pagamento testadas no ambiente de testes do Mercado Pago | Python, PostgreSQL (Supabase), Google Cloud Run, Cloud Scheduler, Secret Manager, Resend |
| **Plataforma de eventos e cursos online** | Em operação: recebe pagamentos com Stripe Connect e Mercado Pago e faz o split da comissão da plataforma automaticamente; multi-tenant (um espaço por parceiro); integrações com Hotmart e Google Calendar | TypeScript, Node.js, MySQL, Docker, VPS Linux |

## Outros projetos
| Projeto | O que é | Status |
|---|---|---|
| Precificador | SaaS de organização financeira para criadores de cursos, integrando plataformas de venda por API; testes e CI | Em pausa |
| Comparador de preços de encartes | Foto do encarte, extração com IA de visão (Claude) e normalização de produtos | Em andamento |
| `doc-extract` | Extração estruturada de documentos com LLM, validações, pipeline (Prefect) e API (FastAPI) | Em construção |
| `rag-estudo` | Perguntas e respostas sobre documentos com embeddings e busca vetorial | Planejado |

## No que trabalho
- **Uso no dia a dia:** Python, Flask, FastAPI, PostgreSQL, MySQL, SQLite, APIs REST, webhooks, pytest, ruff, Docker, Git, GitHub Actions, Redis, Google Cloud Run
- **Já pratiquei (exercícios):** RabbitMQ, Kubernetes, Terraform, microsserviços
- **Estudando agora:** RAG e LLMs, orquestração com Prefect, TDD

## Como trabalho com IA
Uso Claude Code e outros assistentes todos os dias. Os projetos acima foram construídos com assistência de IA, sob minha direção e revisão, e valido o resultado com testes, scripts de auditoria e pagamentos de teste. Também treino programar sem ela. Nos projetos públicos há uma seção **"Como usei IA"**, com o que pedi, onde ela errou ou onde a decisão foi minha, e como corrigi: por exemplo, o Whisper inventando "Obrigado." em silêncio, uma biblioteca de áudio que derrubava o programa, e um teste de instalador que passava no meu computador e falhava no servidor do GitHub.
