# Relatório Simplificado de Validação Cruzada — Etapa 2

## 6.1 Identificação

| Item | Informação |
| --- | --- |
| Grupo avaliador | `seguranca-grupo-esterMarina-gabrielTrindade-lorena` (Ester Marina, Gabriel Trindade e Lorena Alice) |
| Grupo / projeto avaliado | `seguranca-grupo-esterMarina-gabrielTrindade-lorena` (autoavaliação; validação cruzada na própria ferramenta) |
| Repositório | https://github.com/gbieltrindade/seguranca-grupo-esterMarina-gabrielTrindade-lorena |
| Versão avaliada | Tag `v1.0-entrega` / commit `623ccd0` |
| Data da execução | 30/11/2026 |

## 6.2 Ambiente de testes

| Item | Informação |
| --- | --- |
| Sistema operacional | Linux (kernel 6.18), shell `bash` |
| Runtime | Python 3.13.18 |
| Bibliotecas | `cryptography` 50.0.2 (com `cffi` 2.1.1 e `pycparser` 3.12), instaladas via `pip install -r requirements.txt` |
| Ferramentas independentes de conferência | `sha256sum`, `hashlib` (`python -I -c`) e OpenSSL |

**Desvio em relação ao ambiente previsto no roteiro.** O roteiro previa Windows/PowerShell com Python 3.13.5. A execução foi feita em Linux/bash com Python 3.13.18, porque este foi o ambiente disponível. Os equivalentes foram: `Get-FileHash -Algorithm SHA256` → `sha256sum` e `hashlib`; `$LASTEXITCODE` → `$?`, registrado no log como *exit code*. Os resultados não comprovam o comportamento em Windows.

**Isolamento adotado:**

- Todos os artefatos foram criados em `.tmp_validacao_etapa2/`: ambiente virtual `venv`, documento fictício, chaves `.pem`, assinaturas `.sig` e a cópia da ferramenta usada como "avaliador".
- O diretório foi removido ao final, e a remoção foi verificada no log.
- `src/seguranca.py` não foi modificado. O SHA-256 do arquivo antes e depois é idêntico (`c5f474d0…b85b0c`), `git diff HEAD -- src/` retornou vazio e `git status` estava limpo.
- Foram usados somente dados fictícios.

## 6.3 Resultados dos testes

Evidência completa em `docs/evidencias/validacao_cruzada_t01_t08.txt`. Cada referência abaixo aponta para a seção de mesmo nome no arquivo.

| ID | Teste | Resultado esperado | Resultado observado | Estado | Evidência |
| --- | --- | --- | --- | --- | --- |
| T01 | Instalação e execução conforme README | Tag existe; dependências instalam; `--help` roda | Tag `v1.0-entrega` aponta para `623ccd0`; `pip install -r requirements.txt` concluído; `--help` listou os 5 comandos, exit code 0 | **AP** | Seção "T01" |
| T02 | SHA-256 de arquivo conhecido | 64 hex minúsculos, igual ao cálculo independente, exit 0 | `c28f3f17…81d814`: formato correto, idêntico a `sha256sum` e `hashlib`, exit 0 | **AP** | Seção "T02" |
| T03 | Modificar arquivo e comparar com hash original | `check` original → 0; arquivo alterado → ≠ 0 | Original: "HASH CONFERE", exit 0. Com 1 byte alterado: "HASH DIVERGENTE", exit 1 | **AP** | Seção "T03" |
| T04 | Gerar par de chaves Ed25519 | PEM PKCS#8 e SPKI válidos, exit 0 | Cabeçalhos `BEGIN PRIVATE KEY` e `BEGIN PUBLIC KEY`; OpenSSL reconhece `ED25519`; a pública corresponde à privada; exit 0 | **AP** | Seção "T04" |
| T05 | Assinar e verificar arquivo original | `.sig` com 64 bytes; `verify` válido, exit 0 | `.sig` com 64 bytes; "ASSINATURA VÁLIDA", exit 0 | **AP** | Seção "T05" |
| T06 | Alterar arquivo após assinatura | Assinatura rejeitada, exit ≠ 0 | "ASSINATURA INVÁLIDA", exit 1 | **AP** | Seção "T06" |
| T07 | Verificar com outra chave pública | Assinatura rejeitada, exit ≠ 0 | "ASSINATURA INVÁLIDA", exit 1 | **AP** | Seção "T07" |
| T08 | Interoperabilidade cruzada | Assinatura de 64 bytes gerada por instância independente é aceita, exit 0 | `.sig` de 64 bytes gerado pela instância "avaliadora" foi aceito pela ferramenta avaliada ("ASSINATURA VÁLIDA", exit 0). O OpenSSL também aceitou (verificação complementar) | **AP** | Seção "T08" |

**Resumo:** 8 testes executados, 8 AP, 0 RE e 0 BL.

## 6.4 Não conformidades

Não foram observadas não conformidades nos testes executados (T01 a T08). Nenhum teste foi classificado como RE ou BL, e por isso não há registros `NC-xx`.

As observações da seção 6.5 não reprovam nenhum teste.

## 6.5 Conclusão técnica

**Grau de atendimento aos requisitos.**

- Hash SHA-256: saída em 64 caracteres hexadecimais minúsculos, idêntica à de `sha256sum` e `hashlib`.
- Chaves: PEM PKCS#8 (privada) e SubjectPublicKeyInfo (pública), ambas Ed25519, reconhecidas pelo OpenSSL.
- Assinatura: binária, de exatamente 64 bytes.
- Detecção de adulteração: `check` e `verify` retornaram `1` (divergência) em T03, T06 e T07. Não houve falso positivo no caso íntegro (T03 e T05, ambos com exit 0).
- Códigos de saída: coerentes com o README (`0` sucesso, `1` falha de verificação, `2` erro).

**Interoperabilidade (T08).** Uma assinatura gerada por uma instância separada da ferramenta, exportada da mesma tag e executada com chaves próprias, foi aceita pela ferramenta avaliada. O OpenSSL, implementação independente, também validou essa assinatura e a de T05. Isso indica que a ferramenta aplica Ed25519 diretamente sobre os bytes do arquivo, sem pré-hash, como descrito no contrato do README.

**Limitações técnicas observadas:**

1. **Ambiente.** A execução foi em Linux/bash e Python 3.13.18, não em Windows/PowerShell e Python 3.13.5 como previsto. O README declara "testado em 3.12"; a versão 3.13 funcionou sem alterações. O comportamento em Windows não foi exercitado.
2. **Autoavaliação.** A "instância independente" do T08 é uma cópia do mesmo código-fonte. A independência real vem da conferência complementar com OpenSSL, mas não houve teste contra a ferramenta de outro grupo.
3. **Documentação (menor).** O README manda executar `cd Trabalho-Criptografica` após o `git clone`, mas o clone cria um diretório com o nome do repositório (`seguranca-grupo-…`). O passo exige um ajuste manual. Isso não impediu a instalação nem a execução, e o T01 foi mantido como AP.
4. **Escopo.** Os testes cobrem os cenários T01 a T08 com um documento fictício pequeno. Casos de borda (arquivo vazio, PEM corrompido, chave de outro algoritmo, arquivos grandes) não foram reexecutados nesta etapa; a suíte `unittest` do repositório os cobre, segundo o README.

**Classificação final: CONFORME.** Todos os testes T01 a T08 foram aprovados com base na saída real obtida, incluindo a interoperabilidade (T08). As limitações acima não afetam o veredicto, mas convém uma nova execução em Windows se esse ambiente for exigido pela avaliação.
