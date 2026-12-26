qgistor

Plugin QGIS para exportar mapas, camadas, atributos filtrados e notas técnicas diretamente para relatórios Quarto (PDF, HTML e RevealJS) com integração em R.

Sobre o Projeto

O qgistor automatiza a geração de relatórios técnicos e apresentações a partir de um projeto aberto no QGIS. Ele captura o mapa da tela (com fallback via QgsMapRendererParallelJob), extrai metadados e tabelas de atributos filtradas, permite escrever notas e observações específicas por camada e gera documentos Quarto (.qmd) prontos para renderização em:

PDF (via LuaLaTeX e knitr::include_graphics)

HTML (tema Cosmo, autossuficiente com imagem em base64)

RevealJS (apresentação de slides interativa)

Principais Funcionalidades

Interface em duas abas construída 100% em PyQt (sem dependência de arquivos .ui externos).

Seleção granular de camadas e colunas com botões rápidos (Todas / Nenhuma).

Anotações por camada (_notes_by_layer) salvas em tempo real e inseridas automaticamente no relatório e nos slides.

Filtros de feições: todas as feições, apenas selecionadas no mapa ou por expressão QGIS.

Prévia Markdown editável antes da exportação final.

Exportação automática do mapa (mapa_tela_qgis.png) via mapCanvas().saveAsImage com fallback em QgsMapRendererParallelJob.

Resumo tabular via R usando dplyr::bind_rows e knitr::kable.

Detecção automática do Quarto CLI no sistema (ou caminho manual informado pelo usuário).

Pré-requisitos

QGIS 3.28+

Quarto CLI instalado (quarto.org)

R com os pacotes knitr e dplyr

LuaLaTeX / TinyTeX (necessário apenas para gerar PDF)

Instalação

Opção A — Via ZIP (recomendada)

Baixe o qgistor.zip da aba Releases (ou compacte a pasta qgistor/ sem __pycache__).

No QGIS, acesse Complementos → Gerenciar e instalar complementos... → Instalar a partir do ZIP.

Selecione qgistor.zip e clique em Instalar complemento.

Reinicie o QGIS e confirme se qgistor está marcado em Instalados.

Opção B — Instalação manual

Copie a pasta qgistor/ para o diretório de plugins do seu perfil QGIS:

Windows: %APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\qgistor

Linux: ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/qgistor

macOS: ~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/qgistor

Ative em Complementos → Gerenciar e instalar complementos... → Instalados, ou pelo Console Python do QGIS:

from qgis.core import QgsSettings
from qgis.utils import updateAvailablePlugins, loadPlugin, startPlugin

QgsSettings().setValue("PythonPlugins/qgistor", True)
updateAvailablePlugins()
loadPlugin("qgistor")
startPlugin("qgistor")


Recarregar durante o desenvolvimento

from qgis.utils import reloadPlugin, plugins

reloadPlugin("qgistor")
plugins["qgistor"].run()


Como Usar

Abra seu projeto no QGIS e posicione o mapa na área de interesse.

Clique no botão qgistor (QGIS to R) na barra de ferramentas ou em Complementos → qgistor.

Defina a pasta de saída, o título, o autor e (se necessário) o caminho do quarto.exe.

Na aba 1. Dados:

Marque as camadas desejadas.

Selecione cada camada para escolher as colunas e adicionar observações/notas técnicas.

Configure o filtro de feições e o limite máximo de linhas por tabela.

Na aba 2. Formatos e Texto:

Escolha os formatos (PDF, HTML, RevealJS ou Todos), se deseja anexar o mapa e se o Quarto deve renderizar automaticamente.

Edite a Introdução e, se desejar revisar o texto gerado, clique em Atualizar prévia Markdown.

Clique em Exportar.

Contribuição

Contribuições são bem-vindas! Consulte o arquivo CONTRIBUTING.md para ver o fluxo de desenvolvimento e envio de Pull Requests.

Histórico de Versões

Consulte o CHANGELOG.md para acompanhar todas as mudanças do projeto.

Licença

Distribuído sob a licença MIT. Veja LICENSE para mais informações.

Autor

Jose A. D. Cacciatore
