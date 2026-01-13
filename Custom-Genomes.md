# Working with Custom Genomes

SQANTI-browser supports visualization on custom genome assemblies using standard `.2bit` files. This is particularly useful for non-model organisms or when working with de novo assemblies where a UCSC-hosted genome (like hg38 or mm10) is not available.

## What is a 2bit file?

A `.2bit` file is a highly efficient binary format used by the UCSC Genome Browser to store complete genomic sequences. It allows the browser to display the reference DNA sequence when zooming in to the base level.

## Usage

To use a custom genome, simply provide the path to your `.2bit` file using the `--twobit` argument:

```bash
python sqanti3_to_UCSC.py \
    --gtf corrected.gtf \
    --classification classification.txt \
    --output my_custom_hub \
    --genome my_assembly_v1 \
    --twobit /path/to/my_assembly.2bit
```

### What happens automatically?

When you provide a `.2bit` file, SQANTI-browser performs several automated steps to ensure your hub works seamlessly:

1.  **Chromosome Sizes:** It automatically extracts chromosome names and lengths from the `.2bit` file to generate the required `chrom.sizes` information. You do *not* need to provide a separate `--chrom-sizes` file.
2.  **File Bundling:** The `.2bit` file is copied into the output directory (e.g., `my_custom_hub/my_assembly_v1/my_assembly_v1.2bit`). This makes the hub completely self-contained and portable.
3.  **Hub Configuration:** The `genomes.txt` file is automatically configured with special parameters for "user-defined" genomes:
    *   `twoBitPath`: Points to the bundled 2bit file.
    *   `organism`, `description`, `scientificName`: Set to "user-defined".
    *   `defaultPos`: Automatically calculated to show the first 5000 bases of the largest chromosome, ensuring the browser opens to a valid location.
    *   `htmlPath`: Points to an auto-generated description page.
4.  **Description Page:** A simple HTML page (`genome_description.html`) is created listing all chromosomes and their lengths, which appears in the browser's genome information area.

## Prerequisites

To use this feature, you must have the `twoBitInfo` tool installed. This is handled automatically if you use the `install_ucsc_tools.sh` script provided with SQANTI-browser.

```bash
# Install all required tools including twoBitInfo
bash install_ucsc_tools.sh
```

## Creating a 2bit file from FASTA

If you only have a FASTA file of your genome (e.g., `genome.fasta`), you can easily convert it to 2bit format using the `faToTwoBit` tool (also available from UCSC):

```bash
# Download tool if needed
wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/faToTwoBit
chmod +x faToTwoBit

# Convert
./faToTwoBit genome.fasta genome.2bit
```

