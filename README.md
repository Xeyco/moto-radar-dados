# moto-radar-dados

Arquivos de dados de um aplicativo pessoal de navegação para moto. Este repositório guarda só os dados; os arquivos ficam nas *Releases*.

- `regiao.pmtiles` — mapa vetorial recortado do build mundial do [Protomaps](https://protomaps.com). © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright), licença ODbL.
- `radares.json` — pontos de fiscalização eletrônica da região, derivados da base [Pardal](https://github.com/murkiriel/pardal) (ODbL 1.0), que reúne DNIT, ANTT, DER-MG, SEINFRA-BA, Inmetro, PRF e OpenStreetMap, mais pontos do DER-ES com posição estimada pelo km. Distribuído sob a mesma ODbL 1.0.
- `busca.db` — índice de busca de lugares (cidades, bairros, ruas e pontos de interesse) derivado do OpenStreetMap, ODbL.
- `alertas.json` — lombadas, pedágios e passagens de nível do OpenStreetMap, ODbL.
- `W*.rd5` — segmentos de roteamento do [BRouter](https://brouter.de) (derivados do OpenStreetMap, ODbL), redistribuídos sem alteração.
- `versao.json` — versão, tamanho e sha256 de cada arquivo.

Os dados podem estar desatualizados ou errados. Respeite sempre a sinalização da via.
