Welcome to the trabalho wiki!
Roteiro de Atividades - requisitos Este roteiro de trabalho inclui o pacote jsh.zip, que possui os arquivos de código-fonte básicos do jsh, nosso shell. Estes arquivos têm algumas funcionalidades e estrutura do programa pré-desenvolvidas. O que cada aluno deverá fazer é incrementá-los de acordo com o roteiro de atividades que se inicia a seguir:

1. (1 ponto) Implemente o método exibirPrompt(), que escreve o prompt de linha de co- mando do shell, que indica qual o usuário está utilizando e qual o diretório de trabalho atual.

O prompt do nosso shell é da forma “login#UID:workdir>”. Como exemplo, se tivermos um usuário cujo UID é 1337, nome de login é “alunos2012”, e o diretório atual de trabalho1 do processo do shell é “/home/shared/”, o prompt será da seguinte forma: alunos2012#1337:/home/shared/% 2. (1 ponto) O método lerComando() é responsável por ler o comando digitado pelo usuário e criar uma instância da classe ComandoPrompt, que será utilizada adiante pelo programa do shell para interpretar e executar o comando. As especificações desse método e do construtor de ComandoPrompt encontram-se como javadocs no código-fonte. Leia-as e implemente-as. 3. (2 pontos) O método executarComando() recebe o comando lido e seus parâmetros para realizar uma ação, desde que o comando seja entendido e suportado. A lista de comandos suportados é a seguinte: (a) encerrar: termina o programa retornando 0 (significa que terminou com sucesso, sem erros); (b) relogio: exibe a data e a hora atual do sistema. Implementar esta ação no método exibirRelogio(); (c) la: lista os nomes de todos os arquivos e diretórios do atual diretório de trabalho, um em cada linha. Implementar esta ação no método escreverListaArquivos(). (d) cd: cria um novo diretório com nome definido pelo primeiro argumento em ComandoPrompt::getArgumentos. Este diretório é colocado no diretório atual de trabalho. Implementar esta ação no método criarNovoDiretorio; (e) ad: apaga o diretório especificado pelo primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no método apagarDiretorio;

(f) mdt: troca o atual diretório de trabalho pelo especificado pelo primeiro argu- mento em ComandoPrompt::getArgumentos. Implementar esta ação no método

mudarDiretorioTrabalho();

4. (2 pontos) O nosso shell deve ser capaz de executar comandos de terceiros, ou seja, ou- tros programas instalados no computador. Essa funcionalidade é cumprida pelo método

executarPrograma(), que é chamada por executarComando() caso o comando não seja nenhum dos pré-definidos pela questão 3. Para ficar mais claro, siga a sequência: 1Current working directory.

1. executarComando() recebe o comando e argumentos digitados pelo usuário;

2. executarComando() verifica se o comando digitado se refere a alguma das funciona- lidades embutidas no shell, implementadas na questão 3;

3. Se comando não for nenhum dos embutidos, executarComando() repassa o comando e argumentos para executarPrograma(); 4. executarPrograma() obtém uma lista com todos os arquivos do diretório de trabalho atual e verifica se algum deles tem o mesmo nome do comando. Se não houver, o shell indica que o comando ou programa não existe e abre o prompt para o usuário; 5. Se houver um arquivo com o mesmo nome de comando, executarPrograma verifica se esse arquivo tem permissão de execução. Se não houver, o terminal indica que o arquivo não tem permissão para execução; 6. Se o arquivo tiver permissão, executarPrograma() cria um novo processo2

, que inicia execução enquanto o processo do shell espera por seu término para prosseguir para o próximo comando.

7. Quando o processo lançado se encerrar, o shell volta ao prompt, lançando uma mensa- gem indicando erro na execução do processo filho caso seu valor de retorno seja diferente

de 0.