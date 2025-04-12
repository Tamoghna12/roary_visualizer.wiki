# Welcome to the roary_visualizer wiki!

## 🧬 Roary Plot Automation Script

This script automates the generation of interactive and static visualizations from the output of [[Roary](https://sanger-pathogens.github.io/Roary/)](https://sanger-pathogens.github.io/Roary/), a bacterial pangenome analysis tool. It processes summary statistics and gene presence/absence matrices to generate:

- 📊 **Interactive and static bar plots** of gene category distribution
- 🥧 **Interactive and static pie charts** of pangenome structure (core, soft-core, shell, cloud)
- 🌲 **Static gene presence/absence matrices** aligned with phylogenetic trees

### 📁 Input Requirements

Each folder in your Roary output directory must contain the following files:

- `summary_statistics.txt`
- `gene_presence_absence.csv`
- `accessory_binary_genes.fa.newick` *(optional but required for matrix visualization)*

### 🛠️ How to Use

#### 1. **Install Required Packages**

Make sure you have the required Python packages installed:

```bash
pip install pandas plotly matplotlib seaborn biopython tqdm
```

#### 2. **Run the Script**

You can run the script from the command line:

```bash
python roary_plotter.py --input_dir /path/to/roary_output_directory
```

If you don’t pass the `--input_dir` flag, it will prompt you to enter the path interactively.

#### 3. **Output Files**

For each valid Roary output folder, the script generates:

- `*_barplot.html` and `*_barplot.png`
- `*_pie.html` and `*_pie.png`
- `*_matrix.png` *(only if the tree file is present)*

All files are saved in their respective input folders.

### 🔍 Example Folder Structure

```
roary_results/
├── Species_A_Results/
│   ├── summary_statistics.txt
│   ├── gene_presence_absence.csv
│   ├── accessory_binary_genes.fa.newick
│   └── ...
├── Species_B_Results/
│   └── ...
```

### 📌 Notes

- The bar chart uses the 1st and 3rd columns of `summary_statistics.txt`.
- Gene presence/absence heatmaps will only be created if a corresponding `.newick` tree file exists.
- Non-conforming folders (missing required files) will be skipped with a warning.

---