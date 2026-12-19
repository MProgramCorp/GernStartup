# GernStartup

GernStartup é um software utilitário portátil desenvolvido pela **MProgram Corp.** com o intuito de analisar o desempenho de inicialização do Windows, identificar os programas, serviços e drivers que mais atrasam o boot e gerenciar inicializadores de forma segura e reversível.

---

## Pré-requisitos

- **Sistema Operacional**: Windows 10 ou Windows 11 (64-bit). *(Obs: Em outras versões do Windows, o GernStartup não foi testado!)*
- **Permissões**: Pode ser executado como usuário padrão para consultar a telemetria e gerenciar itens do usuário atual. Para alterar inicializadores globais do sistema, o aplicativo oferece reinício rápido como **Administrador** diretamente pela interface.

O GernStartup é um aplicativo 100% portátil, pronto para uso direto, sem dependências externas e sem necessidade de instalador.

---

## Funcionalidades

### Painel de Performance & Histórico de Boot
- **Tempo Total de Boot**: Exibe o tempo total da inicialização selecionada com comparação automática em relação ao boot anterior.
- **Divisão do Boot**: Mostra visualmente quanto tempo foi gasto na inicialização principal do sistema e no carregamento pós-boot (área de trabalho e aplicativos).
- **Pontuação de Eficiência**: Classifica o desempenho do boot (*Excelente*, *Bom*, *Moderado* ou *Crítico*) considerando o tempo total e o impacto causado por programas de terceiros.
- **Histórico dos Últimos Boots**: Permite navegar pelas inicializações recentes do Windows para comparar resultados antes e depois das otimizações.

### Gargalos do Boot
- **Detecção de Atrasos**: Lista os aplicativos, serviços e drivers que causaram lentidão na inicialização selecionada, classificados por nível de impacto (*Baixo*, *Moderado*, *Alto* e *Crítico*).
- **Busca e Filtros**: Pesquise pelo nome do item ou filtre rapidamente por categoria (*Todos*, *Aplicativo*, *Serviço* ou *Driver*).
- **Ações Rápidas**: Desative, reative, aplique atraso inteligente ou abra a pasta do arquivo diretamente na lista de gargalos.

### Inicializadores Ativos
- **Inventário Completo**: Reúne os itens configurados para iniciar junto com o Windows em uma única visualização, com busca e filtros por status (*Todos*, *Ativos*, *Desativados* e *Atrasados*).
- **Ativação e Desativação Segura**: Desative programas sem apagar suas configurações originais, podendo reativá-los com um clique quando quiser.
- **Atraso Inteligente (Smart Delay)**: Em vez de desativar um programa importante, adie sua abertura após o logon (com presets de **30 s**, **60 s**, **120 s** ou tempo personalizado) para aliviar o carregamento inicial — 100% reversível em 1 clique.

---

## Como usar

1. Faça o download do [GernStartup v1.0.0](https://github.com/MProgramCorp/GernStartup/releases/tag/v1.0.0) (versão mais recente).
2. Execute diretamente o arquivo `GernStartup.exe` — não requer instalação.
3. Aguarde a leitura inicial do histórico de boot e dos inicializadores ativos (você pode clicar em **Atualizar** a qualquer momento).
4. Use as abas **Gargalos do Boot** e **Inicializadores Ativos** para identificar o que está deixando o Windows mais lento, desativar itens desnecessários ou aplicar o **Atraso Inteligente**.
5. Caso tente modificar um item global do sistema sem privilégios elevados, o aplicativo exibirá a opção **Reiniciar como Administrador** automaticamente.

---

## Sugestões e Relato de Problemas

Feedbacks para o projeto são sempre bem-vindos! Se você tiver alguma sugestão, melhoria ou encontrar algum problema:
1. Abra uma **Issue** relatando o caso ou propondo uma nova funcionalidade.

---

## Contato

- **Suporte**: [suporte@mprogram.com.br](mailto:suporte@mprogram.com.br)
- **Sugestões e Contato Geral**: [contato@mprogram.com.br](mailto:contato@mprogram.com.br)
- **Organização GitHub**: [MProgramCorp](https://github.com/MProgramCorp)

---

## Licença

Todos os direitos reservados à **MProgram Corp.**

## Notas de Lançamento

Acompanhe o histórico completo de versões na aba [Releases](https://github.com/MProgramCorp/GernStartup/releases) do GernStartup.

---

Agradecemos pelo seu apoio contínuo ao **GernStartup**. Estamos comprometidos em oferecer a melhor experiência possível. Entre em contato conosco para sugestões ou feedback.
