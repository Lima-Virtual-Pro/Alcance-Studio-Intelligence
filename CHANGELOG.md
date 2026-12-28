## 5.6.2 — Botão da arte no celular e erro de envio em linguagem simples

- Botões com rótulo longo quebram o texto em telas estreitas; "Preparar imagem para publicação (sem publicar)" não fica mais cortado à direita.
- Falha de rede ao falar com o servidor de publicação mostra mensagem simples com o próximo passo (baixar o JPEG e publicar manualmente ou tentar de novo), sem o erro técnico cru.
- Sem alteração de schema, RLS, contador, conteúdo ou publicação automática (segue indisponível nesta versão).

## 5.6.1 — Correção de rolagem horizontal no celular

- Barra superior reorganizada em telas estreitas: botão de conta, nome e avatar cabem na largura do aparelho; o selo de sessão, que repetia o texto do botão, sai da barra no celular.
- Navegação, grades e cards com largura mínima zerada e trava contra rolagem horizontal da página; página do piloto com a mesma proteção.
- Sem alteração de schema, RLS, contador ou conteúdo.

## 5.6.0 — Lote 2: isolamento e segurança

- Schema e políticas de isolamento por usuário versionados em `supabase/` (com verificação somente leitura antes de aplicar) e botão "Excluir minha conta e dados".
- API com limite de requisições por IP e cabeçalhos de segurança; contrato das Edge Functions e roteiro de teste A/B documentados.
- CSP nas páginas principais e biblioteca de nuvem com versão fixada.

## 5.5.0 — Lote 1 comercial: piloto assistido, legais finais e contador

- Grafia corrigida para Alcance Studio Intelligence em todas as superfícies.
- Termos de Uso e Política de Privacidade únicos e finais (versão 5.5.0, 27/12/2026), com contato e suporte em contato@limavirtual.com.br; endereços antigos redirecionam para os documentos vigentes.
- Página do piloto assistido (`piloto.html`): R$ 497,00 por 30 dias com implantação acompanhada e garantia de 7 dias, sem promessa de alcance e sem publicação automática nesta versão.
- Interface em linguagem simples: removido o formulário de configuração técnica da conta e os termos internos das telas; suporte visível em Configurações e no rodapé.
- API: origem oficial `https://alcancestudio.limavirtual.com.br` incluída no CORS (vale após o deploy no Render).
- Contador de acessos próprio no rodapé, no máximo uma vez por sessão do navegador, sem IP nem cookie; a contagem começa após a execução manual de `supabase/alcance-contador.sql` — até lá, o rodapé informa que o contador está em ativação.

## 5.4.3 — Unificação dos motores e versão única

- Unificada a versão de referência em frontend, módulo de inteligência, biblioteca editorial, workspace comercial, API e PWA.
- Definida `backend/marketing-intelligence/api/analyzer_service.py` como única implementação canônica da API publicada pelo Render.
- Removidas cópias antigas e divergentes do analisador.
- Atualizados testes de saúde e workflows para a versão unificada.

## 5.4.0 — Workspace comercial para autônomos e pequenas operações

- Adicionado Workspace comercial independente da área editorial existente.
- Cadastro local de clientes com segmento, contato e observações.
- Planejamento de campanhas com objetivo, público, briefing e data prevista.
- Fluxo manual de etapas: Planejamento, Em produção, Em aprovação, Aprovada e Concluída.
- Registro de métricas informadas pelo usuário, identificadas como dados manuais.
- Exportação do workspace em JSON.
- Dados do workspace isolados em chave própria do navegador, sem alterar o estado legado de publicações.
- Integração com navegação principal e identificação da versão 5.4.0.

**Limites da entrega:** os dados deste novo workspace são armazenados localmente neste navegador e não são sincronizados entre dispositivos nem com o Supabase. A aprovação é interna e não equivale à publicação automática. Integrações Meta, cobrança, multiusuário e IA generativa não são acrescentadas por esta etapa. A homologação exige execução do CI e testes funcionais no navegador.

## 5.3.0 — Biblioteca editorial segmentada e inteligência local ampliada

- Biblioteca local extraída para `alcance-editorial-library.js`, separada da interface para facilitar manutenção e testes.
- Classificação contextual por seis segmentos: comércio, serviços, educação, tecnologia, saúde institucional e negócios.
- Cada segmento fornece orientação editorial, sequência de desenvolvimento e chamada à ação apropriada.
- Três abordagens mantidas: informativa, educativa e conversa.
- Conteúdo factual continua limitado ao briefing fornecido; preços, datas, resultados, condições e características não são inventados.
- Saúde institucional adota linguagem preventiva e responsável, sem diagnóstico ou tratamento individual.
- Testes de regressão ampliados para classificação dos segmentos e salvaguardas factuais.

**Limites:** a biblioteca é determinística e baseada em regras e termos; não é um LLM, não faz busca semântica nem valida fatos externos. A integração com modelo generativo permanece uma etapa separada, opcional e dependente de backend seguro. A execução do CI e testes no navegador precisam ser confirmados.

# Histórico de versões

## 5.2.2 — Fluxo simples e biblioteca editorial local aprimorada

- O fluxo principal de criação exige somente o assunto. A personalização foi agrupada em uma seção opcional.
- Ação principal simplificada para criar conteúdo profissional.
- Biblioteca local classifica o assunto em guia/tutorial, evento, oferta, comparativo ou tema geral.
- Cada categoria utiliza estruturas próprias e orientações adequadas ao contexto.
- As três versões geradas têm finalidades diferentes: informativa, educativa e conversa.
- Público, tom, objetivo, fatos comprovados, campanha, formato, hashtags e descrição da imagem continuam disponíveis na personalização.
- Quando não há fatos fornecidos, a biblioteca evita inventar preços, datas, benefícios, condições e resultados.
- Módulo de inteligência e API identificados como 5.2.2.
- Suíte de QA estático atualizada para a versão.

**Limites:** a inteligência de geração é local, baseada em regras e biblioteca editorial. Não é um modelo generativo neural nem uma análise semântica avançada. As classificações são heurísticas; as verificações não comprovam fatos nem substituem revisão humana. A execução final da suíte e testes funcionais/deploy precisam ser confirmados.

## 5.2.1 — Qualidade editorial e geração contextual

- Reestruturadas as três abordagens de legenda: informativa, educativa e convite à ação, com diferenças de organização e finalidade.
- Contexto de público e objetivo incorporado aos textos.
- Fatos fornecidos pelo usuário destacados como base da mensagem; quando ausentes, a geração usa linguagem neutra e explicita a falta de dados.
- Chamadas para ação ajustadas ao objetivo selecionado.
- Revisão editorial ampliada de seis para oito verificações: assunto, limite, coerência temática, alegações absolutas, hashtags, chamada para ação, texto alternativo e duplicação literal.
- A revisão apresenta quantidade de itens aprovados e orienta a correção das pendências.
- Texto alternativo permanece dependente da descrição da imagem real informada pelo usuário. Não há análise visual automática de imagem nesta versão.
- Suíte de QA estático adicionada com GitHub Actions para validar sintaxe dos scripts inline e presença dos recursos essenciais.
- API identifica a versão 5.2.1 no endpoint de saúde.

**Limites conhecidos:** a geração editorial desta etapa usa modelos e regras locais, não um modelo generativo externo. As verificações são heurísticas e não comprovam fatos, direitos autorais, conformidade legal, desempenho comercial ou adequação integral a políticas de plataformas. A revisão humana permanece obrigatória.


## 5.4.1 — autenticação e consistência visual
- Página principal: atalho visível para entrar e acessar a conta.
- Configuração pública Supabase carregada de `config.js`, sem exigir redigitação em cada navegador.
- O atalho direciona para o formulário existente de autenticação; mantém o mesmo projeto e sessão.
- Avisos e identificadores antigos 5.2 atualizados para 5.4.1.
- Cache PWA atualizado para entregar os arquivos corrigidos.
