# Novaseq-files-decompression
How to decompress and subsample files from Novaseq sequencing
Start by making a directory call decopressed 
/data/staging/rutendo/novaseq/ora1/decompressed
#Make sure you have the correct path of where the samples .ora files are 
/data/staging/rutendo/novaseq/ora1/

#Decompress files 1 at a time. I need a script for this part
/data/fshmicrot/orad.2.7.0.linux/orad /data/staging/rutendo/novaseq/ora1/26-SA-18031_S451_L006_R2_001.fastq.ora --ora-reference /data/fshmicrot/orad.2.7.0.linux/oradata/refbin -P ./decompressed

#Before running script for decopression add the path for reference first otherwise it will not work. 
#Correct Script for decpression

#!/bin/bash

# --- PATHS ---
ORAD="/data/fshmicrot/orad.2.7.0.linux/orad"
INPUT_DIR="/data/staging/rutendo/novaseq/ora1"
OUTDIR="/data/staging/rutendo/novaseq/ora1/decompressed"
REFDIR="/data/fshmicrot/orad.2.7.0.linux/oradata"

# --- CREATE OUTPUT DIR ---
mkdir -p "$OUTDIR"

# --- RUN ORAD DECOMPRESSION ---
# Stay in current directory (oradata) so ORAD can find homo_sapiens/refbin
# DO NOT cd into INPUT_DIR

for r1 in "${INPUT_DIR}"/*_R1_001.fastq.ora; do
    sample=$(basename "${r1%_R1_001.fastq.ora}")
    r2="${INPUT_DIR}/${sample}_R2_001.fastq.ora"

    echo "Decompressing: $sample"

    "$ORAD" "$r1" \
        --ora-reference "$REFDIR" \
        -P "$OUTDIR" \
        -N

    "$ORAD" "$r2" \
        --ora-reference "$REFDIR" \
        -P "$OUTDIR" \
        -N
done

echo "All samples decompressed."




#Using rasusa for subsampling 
#!/bin/bash

# --- PATHS ---
OUTDIR="/data/staging/rutendo/novaseq/ora1/decompressed"

# --- ACTIVATE ENV ---
conda activate rasusa-4.1.0

# --- RUN RASUSA SUBSAMPLING ---
for r1 in "${OUTDIR}"/*_R1_001.fastq.gz; do
    sample=$(basename "${r1%_R1_001.fastq.gz}")
    r2="${OUTDIR}/${sample}_R2_001.fastq.gz"

    echo "Subsampling: $sample"

    rasusa reads \
        --coverage 80 \
        --genome-size 2.8mb \
        -o "${OUTDIR}/${sample}_R1_001.subsampled.fastq.gz" \
        -o "${OUTDIR}/${sample}_R2_001.subsampled.fastq.gz" \
        "$r1" "$r2"
done

conda deactivate
