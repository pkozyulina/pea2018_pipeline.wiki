
### **Препроцессинг данных**

#### **Установка программ и пакетов**

1. Установить RSEM и Snakemake согласно инструкциям:

- [RSEM](https://github.com/deweylab/RSEM)

- [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

2. Установить bedtools:

- можно установить простой командой из репозитория

<pre><code> sudo apt-get install bedtools </code></pre>

- либо последнюю версию с [гитхаба](https://bedtools.readthedocs.io/en/latest/content/installation.html)

#### **Создание индексов**

3. Скачать референсный трансриптом [Pisum sativum](https://www.ncbi.nlm.nih.gov/Traces/wgs/?val=GDTM01000000)

4. Создать индекс для bowtie2:

<pre><code>bowtie2-build -f /PATHTOREFERENCE/reference.fasta INDEXNAME </code></pre>

5. Создать индекс для RSEM:

<pre><code>rsem-prepare-reference --bowtie2 --bowtie2-path /PATHTOBOWTIE2/bowtie2-2.3.3.1-linux-x86_64/ /PATHTOREFERENCE/reference.fasta INDEXNAME </code></pre>


