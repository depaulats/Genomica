# Recuperação de dados NGS

## Atividade 0 -- Preparando o ambiente

Todas as atividades desta disciplina são feitas em um terminal Linux, com os programas instalados por um gerenciador de pacotes.

**Esta atividade só precisa ser feita uma vez, e só se algo estiver faltando.** Em um terminal Linux, execute:

    conda --version

Se o comando responder com um número de versão, o ambiente já está pronto: **pule direto para a Atividade 1**. Se não for reconhecido, ou se você ainda não tem um terminal Linux para digitá-lo, siga as seções abaixo, cada uma com a sua própria verificação. **Em cada uma, se a verificação passar, não faça nada: vá para a seguinte.**

Quem usa Linux ou macOS já tem o terminal e pode ignorar a seção do WSL.

### Terminal Linux no Windows (WSL)

O [***Windows Subsystem for Linux***](https://learn.microsoft.com/windows/wsl/install) permite rodar uma distribuição Linux dentro do Windows, com acesso aos arquivos das duas máquinas.

**Verifique primeiro.** Nos computadores do laboratório o WSL em geral já está instalado. Abra o menu Iniciar, digite `Ubuntu` e veja se o aplicativo aparece. Se abrir um terminal, **está instalado e não há nada a fazer nesta seção**, siga para a próxima.

Pela linha de comando, a verificação é esta, em um PowerShell comum (não precisa ser administrador):

    wsl -l -v

Se listar uma distribuição, como `Ubuntu`, está instalado. Se devolver erro ou o texto de ajuda do comando, não está.

**Só se não estiver instalado**, abra um PowerShell **como administrador** e execute:

    wsl --install -d Ubuntu

Reinicie o computador, abra o Ubuntu pelo menu Iniciar e crie seu usuário e senha quando solicitado. A partir daqui, todos os comandos da disciplina são digitados nesse terminal, nunca mais no PowerShell.

> Esta é a única etapa que exige privilégios de administrador, e a única que pede reinicialização. Nos laboratórios, convém verificá-la com antecedência junto ao suporte técnico, tudo o que vem depois é instalado na pasta do próprio usuário e não precisa de permissões especiais.

# OBS!!!
> Não rode `wsl --install` em uma máquina que já tem o WSL funcionando. No melhor caso não faz nada, mas pode disparar uma reinstalação desnecessária e consumir a aula.

### Gerenciador de pacotes (Miniforge)

**Verifique primeiro.** No terminal do Ubuntu, execute `conda --version`. Se responder com uma versão, pule para a seção seguinte.

Se não, usaremos o [***Miniforge***](https://github.com/conda-forge/miniforge), uma instalação mínima do `conda` já configurada para o canal [conda-forge](https://conda-forge.org/), do qual o [Bioconda](https://bioconda.github.io/) depende. Ainda no terminal do Ubuntu:

    cd ~
    curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
    bash Miniforge3-$(uname)-$(uname -m).sh

Aceite a licença, mantenha o diretório sugerido (`~/miniforge3`) e responda **yes** quando perguntarem se deseja inicializar o `conda` no seu shell. **Feche e reabra o terminal**, sem isso o comando `conda` não é reconhecido. Confira:

    conda --version
    conda config --show channels

> Se o instalador responder `ERROR: File or directory already exists: '~/miniforge3'`, o Miniforge já estava instalado e só não foi ligado ao shell. Não reinstale: execute `~/miniforge3/bin/conda init bash`, feche e reabra o terminal.

> Instale sempre na pasta do usuário do Linux (`~`), nunca em `/mnt/c/`. O sistema de arquivos do Windows acessado pelo WSL é bem mais lento, e uma instalação de `conda` ali torna qualquer comando lento.

### Configuração dos canais

**Verifique primeiro.** Execute `conda config --show channels`. Se a lista já incluir `bioconda` e `conda-forge`, pule para a seção seguinte. Os comandos abaixo são idempotentes: rodá-los duas vezes não causa problema.

O Bioconda exige que os canais estejam em uma ordem específica, e que a prioridade seja estrita. Sem isso, as instalações demoram muito ou resolvem versões incompatíveis:

    conda config --add channels bioconda
    conda config --set channel_priority strict

> **Por que Miniforge, e não Anaconda ou Miniconda?** Porque o canal `defaults`, usado por padrão naqueles dois, está sujeito aos termos de serviço da Anaconda, que exigem licença paga para organizações com 200 ou mais funcionários ou contratados. O uso em ensino é isento, a Anaconda é gratuita para instituições educacionais, mesmo acima desse limite, quando usada em cursos regulares, mas a isenção não cobre o uso em pesquisa. O Miniforge contorna a questão inteira, porque o conda-forge é mantido pela comunidade e não tem essa restrição. E, como o Bioconda já depende do conda-forge, é de todo modo a instalação mais direta.

### Pasta de trabalho

Crie a pasta que vai guardar os dados da disciplina. Deixá-la no disco do Windows faz os arquivos aparecerem no Explorer, o que ajuda na hora de abrir resultados em outros programas:

    mkdir -p /mnt/c/genomica
    cd /mnt/c/genomica

### Ambientes, e o que é esse `(base)`

Depois de instalar o Miniforge e reabrir o terminal, o prompt passa a começar assim:

    (base) usuario@maquina:~$

O que está entre parênteses é o **ambiente ativo**. Um ambiente é uma pasta isolada com o seu próprio conjunto de programas e bibliotecas, independente do resto do sistema. Em bioinformática isso não é luxo: é comum que dois programas exijam versões incompatíveis da mesma biblioteca, e sem ambientes separados instalar o segundo quebra o primeiro.

O `base` é o ambiente criado pelo instalador. Ele contém o `conda` e pouco mais, e **é para ficar assim**: cada ferramenta da disciplina vai para o seu próprio ambiente. Se o `base` virar um depósito de programas, qualquer conflito de versão passa a afetar tudo de uma vez, e a saída costuma ser reinstalar o Miniforge do zero.

Os comandos que importam são três:

    conda env list              # lista os ambientes; o asterisco marca o ativo
    conda activate sratools     # entra em um ambiente
    conda deactivate            # sai do ambiente atual

É por isso que cada atividade começa com `conda deactivate`: para voltar ao `base` antes de criar um ambiente novo, em vez de criá-lo de dentro de outro. Se o prompt já mostra `(base)`, o comando não faz nada, e isso é esperado.

> **O erro mais comum da disciplina.** Um programa instalado em um ambiente existe **somente enquanto aquele ambiente está ativo**. Você instala o `datasets` no ambiente `seqkit`, fecha o terminal, volta na semana seguinte e recebe:
>
>     datasets: command not found
>
> O programa não foi desinstalado: o ambiente simplesmente não está ativo, porque todo terminal novo abre no `base`. **Antes de concluir que algo falhou, olhe o prompt.** Se estiver `(base)` em vez de `(seqkit)`, o `conda activate seqkit` resolve.

Os ambientes ficam em `~/miniforge3/envs/`, um diretório por ambiente. Para descartar um que deu problema e recomeçar:

    conda env remove -n nome_do_ambiente

### Se não for possível instalar nada

Em máquinas sem permissão para instalar o WSL, há saídas:

- A **Atividade 1** não depende do `conda`: usa apenas `wget`, `grep`, `awk` e `sort`, que existem em qualquer Linux, no macOS e no Git Bash do Windows. Se nem isso houver, os dois arquivos FASTA podem ser baixados colando as URLs no navegador.
- O `conda` é necessário só a partir da **Atividade 2**. O [***Galaxy***](https://usegalaxy.org/) oferece as mesmas ferramentas pelo navegador, sem instalar nada, e serve para acompanhá-la.

## Atividade 1 -- Explorando arquivos FASTA

Esta atividade não exige instalar nada: usa apenas o terminal e comandos que já existem em qualquer Linux.

Antes de obter dados de sequenciamento, convém conhecer o formato em que as sequências circulam. O FASTA é o mais antigo e o mais simples deles, e por isso mesmo o mais usado: uma linha iniciada por `>` abre uma sequência nova, e todas as linhas seguintes, até o próximo `>`, são a sequência, que pode vir quebrada em pedaços de 60, 70 ou 80 caracteres, ou em uma linha única de milhões de bases. **Nada no formato garante onde ficam essas quebras**, e é daí que vem boa parte dos erros de quem processa o arquivo sem perceber.

Navegue até a pasta criada para armazenar seus dados durante a disciplina:

    mkdir -p /mnt/c/genomica # criar, caso ainda não tenha criado
    cd /mnt/c/genomica # entrando no diretório da disciplina

Vamos baixar o cromossomo de *Escherichia coli* K-12 MG1655 (NC_000913.3), o genoma bacteriano de referência, usando o [***E-utilities***](https://www.ncbi.nlm.nih.gov/books/NBK25501/) do NCBI. Dois arquivos, do mesmo registro: a sequência do cromossomo e as proteínas codificadas por ele.

    wget -O ecoli_genoma.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000913.3&rettype=fasta&retmode=text"

    wget -O ecoli_proteinas.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000913.3&rettype=fasta_cds_aa&retmode=text"

    ls -lh ecoli_genoma.fasta ecoli_proteinas.fasta


> **As aspas na URL são obrigatórias.** Sem elas, o terminal interpreta o `&` como pedido para rodar o comando em segundo plano, e o download sai truncado ou vazio. Se o `wget` não existir na máquina, use `curl -o` no lugar de `wget -O`, com a mesma sintaxe.


> O que muda entre os dois comandos é apenas o `rettype`: `fasta` devolve a sequência de nucleotídeos do registro, e `fasta_cds_aa` devolve a tradução de cada região codificadora anotada nele. O mesmo número de acesso, portanto, dá origem a arquivos bem diferentes. O sufixo `.3` é a versão da sequência, **citar um acesso sem a versão torna a análise irreprodutível**, porque o conteúdo muda entre versões.

### Como o arquivo começa

    head -3 ecoli_genoma.fasta
    head -3 ecoli_proteinas.fasta

### Quantas sequências há em cada arquivo

Basta contar as linhas de cabeçalho:

    grep -c "^>" ecoli_genoma.fasta
    grep -c "^>" ecoli_proteinas.fasta

O `^` ancora a busca no início da linha, e não é um detalhe: sem ele, seriam contadas também as linhas que tenham um `>` no meio da descrição.

O genoma tem uma única sequência, o cromossomo circular, e o arquivo de proteínas, alguns milhares. Veja alguns cabeçalhos:

    grep "^>" ecoli_proteinas.fasta | head -5

### Qual o tamanho de cada sequência

Aqui é preciso somar as linhas de sequência de cada registro até encontrar o próximo cabeçalho:

    awk '/^>/ {if (nome != "") print nome "\t" n; nome = substr($1,2); n = 0; next}
         {gsub(/\r/,""); n += length($0)}
         END {if (nome != "") print nome "\t" n}' ecoli_proteinas.fasta > tamanhos.tsv

    head tamanhos.tsv
    wc -l tamanhos.tsv

Dois cuidados nesse comando. O `gsub(/\r/,"")` remove o retorno de carro que arquivos vindos do Windows carregam no fim de cada linha; sem ele, todo tamanho sai um caractere maior e o erro é invisível. E o bloco `END` imprime o último registro, que não tem um `>` depois dele para disparar a impressão; sem ele, a última sequência do arquivo é perdida, sem nenhuma mensagem de erro.

Com os tamanhos em mãos, o resumo:

    awk '{n++; s+=$2; if (min=="" || $2<min) min=$2; if ($2>max) max=$2}
         END {printf "N=%d  total=%d  média=%.1f  min=%d  max=%d\n", n, s, s/n, min, max}' tamanhos.tsv

As maiores e as menores proteínas:

    sort -k2,2nr tamanhos.tsv | head -5
    sort -k2,2n  tamanhos.tsv | head -5

`-k2,2n` ordena pela segunda coluna como número; sem o `n`, "100" viria antes de "99".

Repita o mesmo `awk` no `ecoli_genoma.fasta` e compare: um arquivo tem uma sequência de milhões de bases, o outro tem milhares de sequências de algumas centenas de resíduos. São os dois extremos do que um FASTA pode conter.

### Conteúdo GC do genoma

    grep -v "^>" ecoli_genoma.fasta | tr -d '\n\r' | tr 'acgtn' 'ACGTN' | \
    awk '{t+=length($0); gc+=gsub(/[GC]/,"")} END {printf "GC = %.2f%% (%d de %d bases)\n", 100*gc/t, gc, t}'

O `grep -v` descarta os cabeçalhos, o primeiro `tr` junta tudo em uma linha e o segundo converte minúsculas em maiúsculas, muitos arquivos usam minúsculas para marcar regiões repetitivas (*soft masking*), e ignorar isso subestima o GC. O valor esperado para *E. coli* é ca. 51%.

## Atividade 2 -- SRA Tools

Para obtermos dados NGS de repositórios na internet, é necessário utilizar ferramentas apropriadas, desenvolvidas para tal.

O acesso ao Sequence Read Archive ([SRA](https://www.ncbi.nlm.nih.gov/sra)) do National Center for Biotechnology Information ([NCBI](https://www.ncbi.nlm.nih.gov/)) pode ser feito diretamente pelo site, ou, a depender dos dados a serem obtidos, via terminal.

Para tal, precisamos do [***SRA Tools***](https://github.com/ncbi/sra-tools).

    conda deactivate  # If you are not at (base) environment
    conda create --name sratools
    conda activate sratools
    conda install bioconda::sra-tools

Após a instalação, você precisará configurar o pacote para poder acessar dados públicos e de acesso controlado na nuvem, executando:

    vdb-config -i

Em seguida, habilite o acesso remoto (e) na aba Principal (m) e navegue até Cache (c) para habilitar o compartilhamento local de arquivos (i), saia (x), salve as alterações (y) e confirme (o). Outras configurações podem ser alteradas posteriormente executando o mesmo comando acima.

Navegue até a pasta criada para armazenar seus dados durante a disciplina:

    cd /mnt/c/genomica

Para baixar os dados gerados por De Paula et al. ([2024](https://doi.org/10.7717/peerj.18255)) da esponja carnívora *Lycopodina hypogea* (SRR28641204), execute o comando:

    fasterq-dump SRR28641204 -O /mnt/c/genomica/SRR28641204 --split-files --threads 8 --progress

Após algum tempo, você obterá os arquivos de saída SRR28641204_1.fastq e SRR28641204_2.fastq, cada um com ca. 1 Gb.

    head -n8 SRR28641204/SRR28641204_1.fastq # verificando as duas primeiras sequências do arquivo (R1)
