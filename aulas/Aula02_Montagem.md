# Montagem e anotação de genomas

Esta prática fecha o ciclo da aula teórica: parte de leituras e chega a uma lista de genes com função atribuída. Ela continua a aula 1 e usa a mesma pasta de trabalho, `/mnt/c/genomica`.

O organismo é *Mycoplasmoides genitalium* G37 (NC\_000908.2), antigo *Mycoplasma genitalium*: 580.076 pb e cerca de 500 genes codificadores, o menor genoma entre os patógenos bacterianos humanos conhecidos. Foi escolhido por isso, porque a montagem inteira roda em poucos minutos num notebook comum.

**Tempo estimado:** 60 a 75 minutos, com os ambientes já instalados.

> **As leituras serão simuladas, e isso é de propósito.** Vamos gerá-las a partir do próprio genoma de referência, em vez de baixar dados reais do SRA. Assim sabemos a resposta certa de antemão e dá para medir o quanto a montagem acertou. A contrapartida é honesta: dado simulado é mais limpo que a realidade, e a montagem vai sair melhor do que sairia com sequenciamento de verdade.

**O que você já deve ter da aula 1**

- o `conda` funcionando, com os canais `bioconda` e `conda-forge` configurados;
- a pasta `/mnt/c/genomica`;
- o arquivo `ecoli_proteinas.fasta`, que será reaproveitado na última atividade.

Se algum desses faltar, volte à Atividade 0 da aula 1 antes de continuar.

## Atividade 0: preparando o ambiente

**Verifique primeiro.** Execute `conda --version`. Se não for reconhecido, volte à Atividade 0 da aula 1. Depois confira a ordem dos canais, que é onde quase todo problema de instalação nasce:

```bash
conda config --show channels
```

O `conda-forge` precisa aparecer **antes** do `bioconda`. Quem está em cima tem prioridade, e com `channel_priority strict` o conda é obrigado a tirar do canal de cima tudo o que ele oferecer. Com o bioconda no topo, bibliotecas de sistema ficam presas em versões antigas e a resolução trava, geralmente reclamando de `qt`, `libtiff` ou `libdeflate`. Se a ordem estiver invertida:

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --show channels
```

> O `--add` empurra o canal para o topo, então o último comando executado é o que fica com a maior prioridade. É contraintuitivo e derruba muita gente.

> **Por que fixar o Python.** O QUAST ainda importa `distutils`, que saiu da biblioteca padrão no Python 3.12. Sem fixar a versão, o ambiente pega um Python recente e o programa morre com `ModuleNotFoundError: No module named 'distutils'`. Se isso acontecer num ambiente que já existe, `conda install setuptools` costuma resolver sem refazer nada.

Usaremos três ambientes: um para montar, um para anotar e um só para o Bandage. Separá-los é a regra da disciplina, e aqui há um motivo extra: o Bandage é um programa de janela e arrasta uma pilha gráfica inteira atrás de si. No mesmo ambiente do SPAdes, a resolução de versões trava.

```bash
conda deactivate                          # volte para (base) antes de criar
conda create --name montagem python=3.11  # o QUAST ainda não roda em Python 3.12+
conda activate montagem
conda install bioconda::wgsim bioconda::spades bioconda::quast
```

```bash
conda deactivate
conda create --name anotacao
conda activate anotacao
conda install bioconda::prodigal bioconda::blast
```

```bash
conda deactivate
conda create --name bandage
conda activate bandage
conda install bioconda::bandage_ng
```

Confira as quatro ferramentas:

```bash
conda activate montagem
spades.py --version
quast.py --version
wgsim                     

conda activate anotacao
prodigal -v
blastp -version

conda activate bandage
ls $CONDA_PREFIX/bin | grep -i bandage    # mostra o nome exato do executável
```

## Atividade 1: o genoma de referência

Baixamos duas coisas do mesmo registro, com o E-utilities da aula 1: a sequência do cromossomo, que vira matéria-prima das leituras simuladas, e as proteínas anotadas nele, que servem de gabarito no fim.

```bash
cd /mnt/c/genomica

wget -O mgen_genoma.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000908.2&rettype=fasta&retmode=text"

wget -O mgen_proteinas_ref.fasta "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000908.2&rettype=fasta_cds_aa&retmode=text"

ls -lh mgen_genoma.fasta mgen_proteinas_ref.fasta
```

> As aspas continuam obrigatórias, pelo mesmo motivo da aula 1: sem elas o `&` manda o comando para segundo plano e o download sai truncado.

Confira o que veio:

```bash
head -1 mgen_genoma.fasta
grep -c "^>" mgen_genoma.fasta
grep -c "^>" mgen_proteinas_ref.fasta
```

Uma sequência no primeiro arquivo, o cromossomo circular, e algumas centenas no segundo. **Anote esse segundo número.** É quantos genes codificadores a anotação do NCBI reconhece, e ele volta na Atividade 5.

O cromossomo tem **580.076 pb** e **GC perto de 32%**. Guarde o tamanho: ele entra na conta da cobertura na próxima atividade, e o QUAST vai confirmá-lo na Atividade 4.

## Atividade 2: simulando as leituras

O `wgsim` recorta leituras pareadas de um genoma e insere erros de sequenciamento. É o sequenciador de brinquedo desta prática.

```bash
conda activate montagem
cd /mnt/c/genomica

wgsim -N 100000 -1 150 -2 150 -d 300 -s 30 -e 0.005 -r 0 -R 0 -X 0 -S 42 \
      mgen_genoma.fasta mgen_R1.fastq mgen_R2.fastq

ls -lh mgen_R1.fastq mgen_R2.fastq
head -4 mgen_R1.fastq
```

O que cada opção faz:

| Opção | O que significa |
| --- | --- |
| `-N 100000` | 100 mil **pares** de leituras |
| `-1 150 -2 150` | 150 pb em cada ponta |
| `-d 300 -s 30` | inserto médio de 300 pb, desvio de 30 |
| `-e 0.005` | 0,5% de erro por base |
| `-r 0 -R 0 -X 0` | sem mutações e sem indels |
| `-S 42` | semente do sorteio |

> **Por que zerar as mutações.** Por padrão o `wgsim` introduz polimorfismos antes de recortar as leituras, e aí cada diferença entre a montagem e a referência ficaria ambígua: erro de montagem ou variante simulada? Com `-r 0 -R 0 -X 0`, toda diferença que sobrar é responsabilidade da montagem. Já o `-S 42` faz a turma inteira gerar exatamente as mesmas leituras.

Agora a conta da profundidade, a mesma da aula teórica:

profundidade ≈ (número de leituras × tamanho da leitura) ÷ tamanho do genoma

```bash
awk 'BEGIN {printf "profundidade = %.1fx\n", (2*100000*150)/580076}'
```

O 2 está ali porque cada par tem duas leituras. Devem sair cerca de 52×.

> **Profundidade e cobertura não são a mesma coisa, e quase todo mundo troca os nomes.** Profundidade é **quantas leituras passam, em média, por cada base**, e vem com um **× no fim**. Cobertura é a fração do genoma que recebeu ao menos uma leitura, e vem em porcentagem. Os 52× daqui são profundidade: esta prática ainda não mediu cobertura nenhuma. A cobertura só aparece na Atividade 4, na linha `Genome fraction (%)` do QUAST.
>
> Guarde os dois números e compare no fim. Dá para ter 52× de profundidade média e mesmo assim deixar pedaços do genoma sem nenhuma leitura, porque a **profundidade é uma média e médias escondem buracos**. Para piorar o vocabulário, o campo `cov` que o SPAdes escreve no nome de cada contig chama-se *coverage* mas é profundidade.

## Atividade 3: a montagem

```bash
spades.py --isolate -1 mgen_R1.fastq -2 mgen_R2.fastq -o montagem_mgen -t 4 -m 8
```

- `--isolate` é o modo recomendado para um isolado com boa cobertura. Ele pula a correção de erros das leituras e, com isso, fica bem mais rápido.
- `-t 4` é o número de threads. Ajuste ao seu computador.
- `-m 8` é o teto de memória em GB. Se a máquina tiver menos, baixe o valor.

Leva alguns minutos. Repare nas linhas do tipo `=== K21`, `=== K33`: são os valores de k que o SPAdes testa, um grafo de de Bruijn por valor. Montar com vários k e combinar os resultados é a ideia central do programa.

Ao terminar, olhe a pasta:

```bash
ls montagem_mgen
```

Os arquivos que importam:

| Arquivo | O que é |
| --- | --- |
| `contigs.fasta` | os contigs: o resultado principal |
| `scaffolds.fasta` | contigs que os pares conseguiram emendar, com gaps de N nas junções |
| `assembly_graph_with_scaffolds.gfa` | o grafo de montagem, que abre no Bandage |
| `spades.log` | tudo o que o programa fez; é onde se olha quando dá errado |

> **Aqui os dois primeiros vão sair idênticos, e sem nenhum N.** O SPAdes só emenda contigs quando os pares alcançam de um para o outro, e o nosso inserto de 300 pb é menor que as repetições que quebraram a montagem. Sem nada para emendar, ele copia cada contig para `scaffolds.fasta` como está. Confira com `grep -v "^>" montagem_mgen/scaffolds.fasta | tr -cd 'N' | wc -c`. Scaffolding de verdade exige informação de longa distância: mate-pairs, leitura longa ou Hi-C.

Veja como o SPAdes nomeia os contigs:

```bash
grep "^>" montagem_mgen/contigs.fasta | head -5
```

Sai algo como `>NODE_1_length_228579_cov_17.309533`: o nome já traz o comprimento e a cobertura média do contig. Contigs curtos com cobertura muito acima da média costumam ser repetição colapsada; muito abaixo, artefato de erro ou contaminação. Procure, na sua montagem, os contigs de poucas centenas de pares de bases com `cov` abaixo de 1: são lixo, e o nome já denuncia.

> **Esse `cov` não é a profundidade que você calculou.** O SPAdes reporta cobertura de k-mer, não de base: conta quantas vezes cada k-mer do contig apareceu. Por isso sai bem abaixo dos 52× da Atividade 2. A conversão aproximada é multiplicar a profundidade por (L − k + 1) ÷ L, com L o tamanho da leitura e k o maior valor usado pelo montador, que está no `spades.log`.

> **Se o SPAdes morrer por falta de memória**, baixe o `-m` e feche outros programas. Se insistir, refaça a Atividade 2 com `-N 40000`, cerca de 20× em vez de 52×: a montagem sai pior, mas roda.

### Olhe o grafo (Opcional)

O FASTA de contigs joga fora uma informação que o montador tinha: como os pedaços se conectam. O grafo guarda isso, e o Bandage o desenha.

```bash
conda activate bandage
cd /mnt/c/genomica
BandageNG load montagem_mgen/assembly_graph_with_scaffolds.gfa
```

O `bandage_ng` instala o executável como `BandageNG`; o pacote `bandage` clássico instala como `Bandage`. O `ls` da Atividade 0 diz qual você tem.

Na janela, clique em **Draw graph** e, em *Node colours*, escolha **Color by depth**. Um genoma bacteriano carrega em poucos segundos.

O que procurar: os traços longos e lineares são os contigs. Os nós curtos onde várias linhas convergem, com profundidade bem acima da média, são repetições presentes em várias cópias. São exatamente os pontos onde o montador não soube seguir, desenhados. Guarde a imagem: a próxima atividade mede quanto eles custaram.

> **Se não abrir.** Se a instalação falhou reclamando de `qt6-main`, `libtiff` ou `libdeflate`, o problema é a ordem dos canais: volte à Atividade 0. Se instalou mas o programa morre com `libQt5Core.so.5: version 'Qt_5.15' not found`, o ambiente pegou um Qt velho demais, e é por isso que o Bandage fica num ambiente só dele. Se nada disso aparece e simplesmente nenhuma janela abre, é WSL sem servidor gráfico. Para os três casos existe a mesma saída garantida: baixe a versão pronta em [rrwick.github.io/Bandage](https://rrwick.github.io/Bandage), que traz as próprias bibliotecas e não depende de conda, e no Windows abra `C:\genomica\montagem_mgen\assembly_graph_with_scaffolds.gfa` pelo Explorer. É por isso que a pasta de trabalho da disciplina fica no disco do Windows.

## Atividade 4: avaliando a montagem

Dava para contar contigs e calcular N50 na mão com `awk`, mas com a referência disponível é possível medir muito mais. O QUAST faz tudo num comando.

```bash
conda activate montagem
quast.py -r mgen_genoma.fasta -o quast_mgen -t 4 montagem_mgen/contigs.fasta

less quast_mgen/report.txt
```

O `-r` é o que muda tudo. Sem referência, o QUAST dá número de contigs, tamanho total, N50 e L50. Com ela, dá também quanto do genoma foi recuperado e onde a montagem errou.

As linhas que interessam no `report.txt`:

| Métrica | O que diz |
| --- | --- |
| `# contigs` | quantos contigs, contando só os de 500 pb ou mais |
| `Total length` | soma dos contigs; compare com os 580.076 pb da referência |
| `N50` e `L50` | contiguidade, como definidos na aula |
| `Genome fraction (%)` | a cobertura: fração da referência com pelo menos um contig alinhado |
| `# misassemblies` | junções que não existem na referência |
| `# mismatches per 100 kbp` | erros de base |
| `Duplication ratio` | acima de 1, há trecho montado mais de uma vez |

> **Cuidado com a contagem de contigs.** Por padrão o QUAST descarta contigs menores que 500 pb, então o número dele é menor que o de um `grep -c "^>"` no mesmo arquivo. Não é discordância, são perguntas diferentes. Para contar tudo, use `--min-contig 0`.

Abra também `quast_mgen/report.html`, com os mesmos números em gráficos, e `quast_mgen/icarus.html`, que desenha cada contig alinhado à referência. O Icarus é a melhor figura desta aula: mostra de uma vez onde os contigs terminam e o que ficou de fora.

**O que esperar.** Com os parâmetros desta prática, a montagem fecha em torno de 19 contigs somando cerca de 581 kb, mas três deles, de aproximadamente 229, 227 e 120 kb, carregam 99% do genoma. O N50 fica perto de 227 kb e o L50 é 2. Os demais têm menos de 2,5 kb, a maioria menos de 400 pb, e é por isso que o padrão do QUAST descarta contigs abaixo de 500 pb. No Icarus aparecem só os três grandes: os outros são pequenos demais para ocupar um pixel na escala da referência.

> **Não espere um contig só.** Mesmo com cobertura boa, leituras limpas e um genoma minúsculo, a montagem quebra. *M. genitalium* carrega várias cópias de uma família repetitiva, as regiões MgPar (Peterson et al., 1995), maiores que as nossas leituras de 150 pb. Uma repetição maior que a leitura não tem como ser atravessada, e nenhum ajuste de parâmetro resolve isso. Só leitura mais longa. Caso queira saber mais: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0015660


> **N50 alto não é sinônimo de montagem boa.** Um N50 excelente com `Total length` bem abaixo do tamanho do genoma significa que você montou bem um pedaço e perdeu o resto. Contiguidade, completude e correção são três coisas: o N50 mede a primeira, o `Genome fraction` a segunda e o `# misassemblies` a terceira. É por isso que vale rodar o QUAST em vez de olhar só o N50.

## Atividade 5: anotação estrutural

Anotação estrutural é achar onde estão os genes. Em procarioto isso é relativamente simples, e o Prodigal resolve num comando, sem banco de dados nenhum.

```bash
conda deactivate
conda activate anotacao
cd /mnt/c/genomica

prodigal -i montagem_mgen/contigs.fasta \
         -o mgen_genes.gff -f gff \
         -a mgen_proteinas.faa \
         -d mgen_genes.fna \
         -g 4
```

`-a` guarda as proteínas traduzidas, `-d` os genes em nucleotídeos e `-f gff` pede GFF3 em vez do formato tipo GenBank, que é o padrão. Roda em segundos.

```bash
head -5 mgen_genes.gff
grep -c "^>" mgen_proteinas.faa
grep -m1 "transl_table" mgen_genes.gff
```

> **Por que `-g 4` explícito.** *Mycoplasma* e *Spiroplasma* usam o código genético 4: nele o TGA codifica triptofano, não parada. O Prodigal tenta adivinhar o código pelo comprimento médio dos genes, e erra com frequência: quando fica no código 11, cada TGA interno corta um gene ao meio e o número de genes quase dobra. Não há mensagem de erro, só um número esquisito. Confira o que ficou gravado:
>
> `grep -m1 "transl_table" mgen_genes.gff`

As colunas do GFF3, que a aula descreveu:

```bash
grep -v "^#" mgen_genes.gff | awk '$3=="CDS" {print $1"\t"$4"\t"$5"\t"$7}' | head -5
```

Contig, início, fim e fita. Coordenadas do GFF3 são 1-based e incluem as duas pontas, diferente do BED.

Agora uma coluna que diz muito sobre a qualidade da montagem:

```bash
grep -o "partial=[01][01]" mgen_genes.gff | sort | uniq -c
```

> `partial=00` é gene completo, com códon de início e de parada dentro do contig. `partial=10` e `partial=01` são genes cortados por uma borda de contig: quanto mais fragmentada a montagem, mais deles. A anotação herda os defeitos da montagem.

> **O asterisco do Prodigal.** Cada proteína termina com um `*`, o códon de parada. Ele conta como caractere e algumas ferramentas reclamam dele, então limpe antes de seguir, porque a Atividade 6 usa o arquivo limpo:

```bash
sed '/^>/! s/\*$//' mgen_proteinas.faa > mgen_proteinas_limpas.faa
grep -c "^>" mgen_proteinas_limpas.faa
```

Por fim, a comparação que interessa:

```bash
grep -c "^>" mgen_proteinas.faa        # genes que nós predissemos
grep -c "^>" mgen_proteinas_ref.fasta  # genes na anotação do NCBI
```

A anotação do NCBI reconhece 524 genes codificadores, e com o código genético certo o Prodigal deve chegar perto disso. **Se você obtiver algo em torno de 1.000, pare: é o código genético.** Confira o `transl_table` e refaça com `-g 4`.

Mesmo acertando, os dois números raramente batem. Sobram genes porque um gene partido entre dois contigs é contado duas vezes; faltam porque a montagem perdeu pedaços. Nenhuma das listas é a verdade: a do NCBI também é predição, só que curada e feita sobre o genoma completo.

## Atividade 6: anotação funcional por homologia

Saber onde o gene está não diz o que ele faz. A forma mais direta de atribuir função é procurar, num banco de proteínas já anotadas, alguma parecida o bastante para que a função provavelmente seja a mesma. Usaremos como banco as proteínas de *E. coli* da aula 1.

```bash
makeblastdb -in ecoli_proteinas.fasta -dbtype prot -out db_ecoli

blastp -query mgen_proteinas_limpas.faa -db db_ecoli \
       -outfmt "6 qseqid sseqid pident length evalue bitscore stitle" \
       -evalue 1e-5 -max_hsps 1 -num_threads 4 -out hits_ecoli.tsv
```

Cada proteína aparece uma vez por acerto. Fique com o melhor de cada uma e veja o resultado:

```bash
sort -k1,1 -k6,6gr hits_ecoli.tsv | awk '!visto[$1]++' > melhores_ecoli.tsv
wc -l melhores_ecoli.tsv
cut -f1,3,7 melhores_ecoli.tsv | head -10
```

A coluna `stitle` traz o cabeçalho da proteína de *E. coli*, com `[gene=...]` e `[protein=...]`. É dali que sai a função que você atribuiria ao gene de *M. genitalium*.

> **Por que não usar `-max_target_seqs 1`.** A opção limita quantas sequências a busca guarda, sem garantir que sejam as de maior escore. O assunto rendeu uma carta de Shah et al. (2019), uma resposta do NCBI e uma correção no BLAST+ 2.8.1. O hábito seguro não custa nada: peça todos os acertos e ordene você mesmo, como acima.

> Poucas proteínas acham par, e com identidade bem abaixo de 100%. As que acham tendem a ser ribossomais, subunidades da RNA polimerase, aminoacil-tRNA sintetases: o núcleo que sobreviveu à redução do genoma e continua reconhecível depois de muito tempo de divergência. E toda função atribuída assim é herdada de outra anotação, que pode ter sido herdada de outra: anotação por homologia é hipótese, e cada `hypothetical protein` no resultado é a hipótese admitindo que não sabe.

## Referências

- Genoma de referência: [NC\_000908.2](https://www.ncbi.nlm.nih.gov/nuccore/NC_000908.2), *Mycoplasmoides genitalium* G37.
- Fraser et al. (1995). The minimal gene complement of *Mycoplasma genitalium*. *Science* 270:397–403. [doi](https://doi.org/10.1126/science.270.5235.397)
- Peterson et al. (1995). Characterization of repetitive DNA in the *Mycoplasma genitalium* genome. *PNAS* 92:11829–11833. [PubMed](https://pubmed.ncbi.nlm.nih.gov/8524858/)
- Bankevich et al. (2012). SPAdes. *Journal of Computational Biology* 19:455–477.
- Gurevich et al. (2013). QUAST: quality assessment tool for genome assemblies. *Bioinformatics* 29:1072–1075. [doi](https://doi.org/10.1093/bioinformatics/btt086)
- Wick et al. (2015). Bandage: interactive visualization of de novo genome assemblies. *Bioinformatics* 31:3350–3352. [doi](https://doi.org/10.1093/bioinformatics/btv383)
- Hyatt et al. (2010). Prodigal. *BMC Bioinformatics* 11:119.
- Camacho et al. (2009). BLAST+: architecture and applications. *BMC Bioinformatics* 10:421.
- Shah et al. (2019). Misunderstood parameter of NCBI BLAST impacts the correctness of bioinformatics workflows. *Bioinformatics* 35:1613–1614. [doi](https://doi.org/10.1093/bioinformatics/bty833)
- Ma L, Jensen JS, Mancuso M, Hamasuna R, Jia Q, McGowin CL, Martin DH. Genetic variation in the complete MgPa operon and its repetitive chromosomal elements in clinical strains of Mycoplasma genitalium. PLoS One. 2010 Dec 20;5(12):e15660. [doi](https://doi.org/10.1371/journal.pone.0015660). [PubMed](https://pubmed.ncbi.nlm.nih.gov/21187921/)