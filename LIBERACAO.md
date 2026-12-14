# Checklist de liberação — antes de protocolar

> Companheiro humano do `make release-check` (a verificação automática). Aqui ficam as
> **decisões e preenchimentos da comissão** que a automação não faz sozinha.
> **Decisões da reunião de 13/08/2026 incorporadas** (ata em `interno/ata-reuniao-2026-08-13.md`).
> Backlog completo do projeto: [PENDENCIAS.md](PENDENCIAS.md).

## 0. Verificação automática
- [ ] `make release-check` **verde** (modo estrito: links, vazamento de `interno/`/`revisoes/`,
      placeholders e consistência dos pontos). Executar novamente para cada versão enviada; ver §4.

## 1. Decisões da comissão (13/08/2026) — destravam o `release-check`
- [x] **Identidade e assinatura:** peças assinadas por **Eduardo de Oliveira Horta (representante)**
      pela **Comissão Viária Estrada das Três Meninas**; contato **comissao.viaria@outlook.com**.
      *(número e data do ofício ficam para o ato do protocolo.)*
      Peças atualizadas: [memorando](relatorios/memorando-externo.md) ·
      [ofício](relatorios/oficio-eptc-rascunho.md) · [anexo](relatorios/anexo-matriz-pontos.md).
- [x] **Canal de protocolo:** **SMAMUS (principal)**, com cópia à **EPTC/SMMU** e às
      **Subprefeituras Centro-Sul e Glória**. As peças pedem que a SMAMUS articule a EPTC para a
      parte de trânsito (vistoria, contagens, semáforos).
- [x] **Lista de pontos:** **P1–P8 + novo P9** (entroncamento Rua Santuário × Av. Oscar Pereira);
      o antigo P9 (rótula Cristiano Kraemer × Juca Batista) foi **retirado**.
- [x] **Demandas D2/D3:** **incluídas** nas peças em **versão genérica** (retorno seguro; avaliação
      de capacidade da Cristiano Kraemer), sem detalhe de condomínio.
- [x] **Questionário:** **em espera** (não é condição do protocolo).
- [x] **Sensibilidade (o que tornar público):** itens 1–5 **privados por ora** (peças em versão
      conservadora); material de contextualização **restrito aos membros**; **repositório público** (os membros
      acessam sem login no GitHub; o cuidado é com dados pessoais de terceiros e documentos não
      públicos, que ficam fora do Git, em `interno/` e `retornos-protocolos/`); sinistros: **dados
      abertos** (Dados Abertos POA e base da EPTC obtida por LAI), que podem ser publicados também por
      registro, por serem anônimos (sem identidade de vítimas).
- [x] **Termos sensíveis:** `interno/termos-sensiveis.txt` **criado**
      — 23 termos conferidos na inspeção de 25/09; atualizar a lista privada antes de cada envio.

## 2. Rechecagem institucional — posição de 09/11/2026
- [ ] **Ata:** a ata da reunião com a EPTC (22/09) foi recebida em 08/10/2026, em versão revisada ainda não final; fechar a versão (no P5, "Dr Vergara" vira "Estr. João Vedana") e cumprir os encaminhamentos (ver [PENDENCIAS.md](PENDENCIAS.md)).
- [ ] **Protocolo principal:** não realizado (confirmado pela comissão em 08/10/2026); a comissão articula reunião com a SMAMUS. Decidir se o ofício segue como protocolo ou como apoio à reunião; número e data só no ato do envio.
- [ ] **LAIs:** 32 pedidos protocolados. O 27 foi respondido em 25/11, 30 dias após o prazo, só com a transcrição da resposta do 14 (fechado sem reexame em 25/11); o 30 foi respondido em 16/11 (projeto de sinalização da rotatória do P2; fechado sem reexame); o 24 foi respondido em 19/11 (Cláusula Nona dada como cumprida em 2017 pela PGM, ligada aos decretos de 2014–2015; fechado sem reexame em 19/11); o 14 foi respondido em 10/11, só sobre o esgoto (certidão de 2013 do coletor tronco do loteamento; rede de água sem resposta; fechado sem reexame em 10/11) (o 18 foi respondido sem localização em 30/09 e remetido à SMAMUS, gerando o 24); o 20 em 15/10 (intermediária) e 26/10 (planta e planilha por e-mail); o 21 foi respondido em 16/09, o 19 em 14/10, em parte (reexame do item "d" apresentado no mesmo dia e indeferido em 27/10: documentos preparatórios); o 23 em 19/10, em parte (TAC do MP não localizado; arquivado sem reexame); o 25 em 05/11, pela PGM (projeto de drenagem não elaborado, adiado até a conclusão das desapropriações; reexame sobre o responsável respondido em 19/11 com o texto do 28, sem tratar da drenagem); o 26 em 05/11 (Parecer 985/1997, Informação 4084/2022 e situação dos quatro processos, sem cronograma; fecha o 16); o 29 em 09/11, em parte (expedientes dos P8 e P5, sem contrapartida confirmada; reexame do item 1 provido em 19/11: Parecer CAUGE 021/2023, sem contrapartida no P8, e Termo de Compromisso não assinado); e o 28 em 09/11, em parte (demolição designada para 28/10 e executada, segundo a comissão; sem notificação ao empreendedor; reexame respondido em 19/11, em parte: demolição cumprida em 28/10, com certidão; cobrança e edificações remanescentes remetidas a nova solicitação). Em 19/11, recurso à CMRI no 25 (prazo final 22/02/2027 no e-SIC) e Pedido 31 à PGM no lugar de recurso no 28 (prazo 14/12, prorrogado em 14/12 para 24/12); Pedido 32 à SMAMUS sobre o EVU do Village Sul (prazo 14/12, prorrogado em 14/12 para 24/12). Consultar os prazos na [tabela atual](relatorios/pedidos-informacao-lai.md#acompanhamento).
- [x] **LOA 2027:** aprovada pela Câmara em 02/12/2026, sem o pleito protocolado e sem dotação específica localizada para o eixo (busca não conclusiva; conferido em 14/12). Calendário conforme [fonte municipal](https://prefeitura.poa.br/smpg/lei-orcamentaria-anual-loa). Restam créditos suplementares ou a LOA 2028.
- [ ] **PDUS/LUOS:** conferir textos finais, vetos, publicação, transição e parâmetros aplicáveis; a resposta do Pedido 6 inclui referências a minutas.
- [ ] **P2:** a SMMU informou (Pedido 5) que o projeto *implantado* no nó é da GPTC-EPTC; a ata de 22/09 registra que o trevo "não possui nenhum projeto atualmente". A EPTC respondeu ao Pedido 30 (018518-26-45) em 16/11/2026 com o projeto de sinalização da rotatória (nov/2024, rev. jan/2025: semáforos de pedestres, lombadas físicas, 30 km/h, sem mudar a geometria), cuja implantação integral depende da acessibilidade a cargo da DCVU-SMSURB (projeto da SMOI, mar/2026). Antes de circular: tirar da ata o "sem projeto" ou qualificá-lo, e decidir se o anexo passa a citar o projeto ([leitura](relatorios/projetos-viarios-ja-aprovados.md#resposta-lai-ao-pedido-30-16112026-projeto-de-sinalização-da-eptc-para-a-rotatória-do-p2-de-2024-com-implantação-integral-à-espera-da-acessibilidade)).
- [ ] **Desenhos e execução:** manter distinta a aprovação histórica, a validade atual, a situação fundiária e a implantação física.
- [ ] **Canais:** confirmar setor de protocolo, encaminhamento das cópias e enquadramento territorial do novo P9.

## 3. Base de evidência e enquadramento técnico
- [x] **Sonda local:** 8.582 medições, 14 rotas, 04/07–01/09/2026; [resumo](dados/tratados/sonda_tempos_resumo.md). R05/R06 medem assimetria direcional, sem isolar o efeito da alça. Coleta pausada em 01/11/2026; a série até essa data só precisa ser reagregada se a comissão quiser usá-la.
- [x] **Sinistros:** base EPTC principal, auxiliar sem filtro de vítimas e [reconciliação por ID na janela comum](dados/tratados/sinistros_reconciliacao.md).
- [x] **Novo P9:** Rua Santuário × Av. Oscar Pereira, pin de 14/08; 55 sinistros EPTC e 17 auxiliares.
- [ ] **LAIs:** incorporar respostas futuras e manter pendências datadas.
- [ ] **Pedido institucional:** preservar o caráter indicativo, a solicitação de vistoria e a validação pela autoridade competente.

## 4. Residuais para o ato do protocolo
- Confirmar número/data do ofício (atualmente nº 01/2026, setembro de 2026; a data já passou e deve ser ajustada no ato).
- Gerar `make pacote` e executar `make release-check`; verificar visualmente o PDF. O gate automático não certifica o conteúdo jurídico nem substitui essa inspeção.
- Conferir a lista privada de termos sensíveis e os anexos que efetivamente serão enviados.

Coleta física comunitária e questionário não são gates deste ciclo.
