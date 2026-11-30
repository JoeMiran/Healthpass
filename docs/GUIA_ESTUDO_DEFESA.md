# Guia de estudo e defesa do HealthPass

Este guia propõe uma ordem de leitura para entender o código sem começar pelos
detalhes de interface ou de rede. Leia primeiro o fluxo executável, depois os
conceitos que esse fluxo chama. Os caminhos abaixo são relativos à raiz do
projeto.

## Antes de ler o código

O HealthPass é uma prova de conceito local. A interface reúne os papéis de
emissor, titular e verificador; os três nós TCP são iniciados na mesma máquina.
As credenciais e identidades usam dados de demonstração. A rede confirma
integridade e estado registado, não prova que um ato médico aconteceu.

## Ordem recomendada

| Ordem | Arquivo | O que procurar | Relação com os próximos |
|---|---|---|---|
| 1 | [`README.md`](../README.md) | Objetivo, comandos para iniciar e limites da demonstração. | Dá o vocabulário e situa os documentos. |
| 2 | [`HealthPassApplication.java`](../src/main/java/pt/healthpass/app/HealthPassApplication.java) | Método `main`: escolhe GUI ou terminal e cria o ponto de entrada. | Ambos os modos usam o coordenador `HealthPassDemo`. |
| 3 | [`HealthPassDemo.java`](../src/main/java/pt/healthpass/app/HealthPassDemo.java) | Cria a sessão, gera chaves, inicia três nós, regista identidades e implementa emitir/apresentar/verificar/revogar. | É a ponte entre interface e serviços de domínio. Leia este arquivo antes de seguir chamadas menores. |
| 4 | [`HealthPassDashboard.java`](../src/main/java/pt/healthpass/gui/HealthPassDashboard.java) | Eventos dos botões e atualização dos painéis. Procure chamadas a `demo.emitir`, `demo.apresentar`, `demo.verificar` e `demo.revogar`. | A GUI apresenta resultados; as regras ficam nos serviços. |
| 5 | [`CredentialIssuer.java`](../src/main/java/pt/healthpass/credential/CredentialIssuer.java) e [`CredentialVerifier.java`](../src/main/java/pt/healthpass/credential/CredentialVerifier.java) | Emissão, assinatura, transação de referência, verificação por critérios e revogação. | Dependem do modelo de credencial, identidade, criptografia e ledger. |
| 6 | [`Credential.java`](../src/main/java/pt/healthpass/credential/Credential.java), [`VaccinationCredential.java`](../src/main/java/pt/healthpass/credential/VaccinationCredential.java) e [`CredentialPresentation.java`](../src/main/java/pt/healthpass/credential/CredentialPresentation.java) | Campos assinados, especialização da credencial e JSON apresentado pelo titular. | O emissor e o verificador operam sobre estes objetos. |
| 7 | [`IdentityService.java`](../src/main/java/pt/healthpass/identity/IdentityService.java), [`Identity.java`](../src/main/java/pt/healthpass/identity/Identity.java), [`DID.java`](../src/main/java/pt/healthpass/identity/DID.java) e [`KeyManager.java`](../src/main/java/pt/healthpass/identity/KeyManager.java) | Como o DID se associa a papel e chave pública; como a posse da chave é provada no registo. | O verificador consulta esta identidade para validar emissor e assinatura. |
| 8 | [`CanonicalSerializer.java`](../src/main/java/pt/healthpass/crypto/CanonicalSerializer.java), [`SignatureService.java`](../src/main/java/pt/healthpass/crypto/SignatureService.java) e [`HashUtil.java`](../src/main/java/pt/healthpass/crypto/HashUtil.java) | JSON determinístico, assinatura RSA e hash SHA-256. | São usados tanto em credenciais como em transações/blocos. |
| 9 | [`Transaction.java`](../src/main/java/pt/healthpass/ledger/Transaction.java), [`Block.java`](../src/main/java/pt/healthpass/ledger/Block.java), [`MerkleTree.java`](../src/main/java/pt/healthpass/ledger/MerkleTree.java) e [`Blockchain.java`](../src/main/java/pt/healthpass/ledger/Blockchain.java) | Como eventos viram transações, como estas são agrupadas e como a cadeia deteta alterações. | O consenso propõe e aprova blocos; o repositório persiste-os. |
| 10 | [`ConsensusEngine.java`](../src/main/java/pt/healthpass/consensus/ConsensusEngine.java), [`ValidatorVote.java`](../src/main/java/pt/healthpass/consensus/ValidatorVote.java) e [`ConsensusCertificate.java`](../src/main/java/pt/healthpass/consensus/ConsensusCertificate.java) | Escolha do proponente, validação da proposta, assinaturas dos votos e quorum. | O nó P2P transporta propostas, votos e blocos entre réplicas. |
| 11 | [`P2PNode.java`](../src/main/java/pt/healthpass/network/P2PNode.java), [`PeerManager.java`](../src/main/java/pt/healthpass/network/PeerManager.java) e [`NetworkMessage.java`](../src/main/java/pt/healthpass/network/NetworkMessage.java) | Servidor TCP, tipos de mensagem e propagação de transações/blocos. | Atualiza cada `Blockchain` local; `HealthPassDemo` espera convergência. |
| 12 | [`ChainRepository.java`](../src/main/java/pt/healthpass/ledger/ChainRepository.java), [`OffChainCredentialStore.java`](../src/main/java/pt/healthpass/storage/OffChainCredentialStore.java) e [`KeyStoreService.java`](../src/main/java/pt/healthpass/storage/KeyStoreService.java) | Diferença entre persistência da cadeia, documentos completos e material de chave. | Explica o que permanece em ficheiro e o que é partilhado na rede. |

Depois dessa sequência, consulte [`ARQUITETURA.md`](ARQUITETURA.md) para o
diagrama completo e [`COMO_FUNCIONA.md`](COMO_FUNCIONA.md) para o roteiro de
demonstração. As classes `IssuerView`, `HolderWalletView`, `VerifierView` e
`AdminView` são esqueletos antigos; a janela efetivamente usada é
`HealthPassDashboard`.

## O fluxo principal, em palavras

1. `HealthPassApplication` inicia o modo gráfico ou terminal.
2. `HealthPassDemo` cria um diretório de sessão, chaves temporárias e três
   `P2PNode`, cada qual ligado à sua própria `Blockchain` e ficheiro JSON.
3. `IdentityService` regista emissor e titular com transações assinadas por
   prova de posse das respetivas chaves privadas.
4. Ao emitir, `CredentialIssuer` valida campos e autorização, assina o JSON
   canónico da credencial e grava o documento completo localmente.
5. O emissor cria uma transação `CREDENTIAL_ISSUED` que contém ID, DIDs e hash,
   propaga-a aos nós e solicita confirmação de bloco.
6. `ConsensusEngine` valida a proposta; validadores autorizados assinam votos.
   Com quorum, o bloco é integrado e replicado nas três cadeias.
7. O titular prepara uma `CredentialPresentation` em JSON. O verificador usa a
   cadeia do nó B para conferir assinatura, hash, autorização, atividade e
   prazo de validade.
8. Revogar acrescenta uma transação `CREDENTIAL_REVOKED`. O histórico de
   emissão permanece; uma verificação posterior falha na condição de atividade.

## Ideias que costumam surgir na defesa

- **Por que canonicalizar o JSON?** A assinatura e o hash são calculados sobre
  bytes. Ordenar propriedades e usar as mesmas regras impede que diferenças
  superficiais de serialização alterem esses bytes.
- **Por que a assinatura exclui `signature`?** Se fosse incluída, seria
  necessário conhecer a assinatura para calcular a própria assinatura.
- **O que fica on-chain?** Transações de registo, emissão (IDs, DIDs e hash) e
  revogação. O documento completo fica off-chain no armazenamento local.
- **O que significa a validação?** Confirma propriedades técnicas do conteúdo
  e do registo; não atesta a verdade clínica da informação.
- **O que significa 2/3?** São necessários dois votos válidos entre três
  validadores configurados. É uma regra PoA simplificada para demonstração,
  sem garantias formais de uma rede de produção.
- **Por que o bloco usa Merkle?** A raiz resume as transações e permite que a
  integridade do conjunto seja recalculada a partir do conteúdo do bloco.

## Leitura dos testes

Os testes em `src/test/java` mostram exemplos de comportamento esperado e são
uma boa segunda passagem, depois de conhecer as classes de produção. Comece
por `IdentityCredentialFlowTest`, `ConsensusEngineTest` e
`P2PNodeIntegrationTest`; depois leia os testes específicos de hash, Merkle,
transação e persistência. Os testes demonstram o protótipo, não substituem a
explicação dos limites do modelo.
