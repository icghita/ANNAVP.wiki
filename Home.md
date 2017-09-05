# Documentation
## Contents
1. Overview
2. What does this software do?
3. Input and output files
4. UI layout
5. How to use this software

## 1. Overview

This software is based on the paper http://www.mdpi.com/1422-0067/17/10/1710 and the UI draws upon http://www.pnas.org/content/110/26/10598. It intends to use artificial neural networks to predict the efficiency of antibodies on different strains of viruses by analyzing the structure of their envelope protein.

## 2. What does this software do?

Artificial neural networks are statistical methods of creating relationships between established patterns and then using those relationships to predict new patterns. This software uses two types of neural networks: feedforward neural networks and self organizing maps. A feedforward neural network requires two sets of data: an input dataset and a target dataset (also called an output), with each entry of the input having a corresponding target entry. After the feedforward neural network has been trained, it can receive a new entry and it will generate an output. A self organizing map requires only an input dataset and it will associate each entry with one of the "neurons" within it, some neurons containing more entries while others containing less. After it has been trained it can accept a new input entry and it will generate the number of the neuron with which the entry has been associated. 

## 3. Input and output files

The input file is a .fasta file and is used for both feedforward neural networks and self organizing maps. This file should store the envelope proteins of the virus strains that are analyzed. Fasta files store proteins by name and a char string which encodes the constituent aminoacids of the protein. Due to the nature of neural networks, the lengths of the entries in the Fasta files must be the same, otherwise, the length of the first entry will be taken as default and all other entries with different lengths will be ignored.
The output file is an excel (.csv) file and is used only for feedforward neural networks. This file should store values pertaining to the efficiency of antibodies against each virus strain, which is typically the I50 value (half maximal inhibitory concentration). The software will search by name strains of viruses in both the .fasta and the .csv file and, when a match is found, associate them with eachother for analysis. The first column should contain the names of virus strains. These names should be the same as those in the .fasta files, otherwise correspondence between the two sets of entries will not be established and such entries will be ignored. Further columns should consist in a header with the antibody name and the I50 values for each virus strain underneath. Any number of antibody columns is allowed.

![](https://github.com/icghita/images/blob/master/excel_file.PNG)

Neural networks are stored in a .mat file. A path to a .mat file is required to create neural networks. If the file at the path location does not exist, it will be created. A .mat file can store any number of neural networks of any type (feedforward, SOM, different encodings, different input sizes, etc.).

## 4. UI layout

The UI has three sections: a "General Parameters" panel, which contains the required parameters for any neural network, a "Feedforward Neural Network Parameters" panel which contains parameters needed only for Feedforward Networks and a "Commands and Output" panel which contains the buttons to utilize the various functions of the software and the output values.

![](https://github.com/icghita/images/blob/master/UI_layout.PNG)

## 5. How to use this software

### a) "General Parameters" panel / Creating a Self Organizing Map

At the top of this panel there is the "Viruses" subpanel in which data regarding to the virus strains input data goes. The first field is the file path of the fasta file containing the viruses and a browse button to search the file using explorer. After choosing a file, the list underneath will be populated with the virus strains' names. The second field is a filter for the virus list, which will filter the names containing the search string. After selecting an entry from the list, the "Details" button can be used to open a new window showing the protein sequence of the protein in single letter format, its length and the indexes of its glycosylation sites if the "Show Glycosylation Sites" checkbox is selected. The filtering is only for searching certain viruses to view them, the software will use the data in the whole fasta file.

![](https://github.com/icghita/images/blob/master/first_panel_viruses.PNG)
![](https://github.com/icghita/images/blob/master/virus_details.PNG)

At the bottom of the panel are the parameters relating to the neural network. The field "ANN Storage Filepath" is the path to the .mat file to store the neural networks. The field "Network Type" selects between "Feedforward Neural Network" and "Self Organizing Map". "Protein Codification" selects between codification "A (Numerical)", which will turn the letter based representation of the proteins in the fasta file to integer representation and feed that to the neural network, and codification "B (Properties)", which will turn each aminoacid letter in the fasta into 6 numbers, representing the properties Volume, Bulkiness, Flexibility, Polarity, Aromacity, Charge, used in "Medicinal Protein Engineering" by Yury E. Khudyakov, Chapter 2, https://www.crcpress.com/Medicinal-Protein-Engineering/Khudyakov/p/book/9780849373688. This will create a much more complicated neural network than codification A, and will take more time to train. On the bottom left there is a list of numbers, each number being the index of a neural network in the .mat file. Selecting a number will display its details in the table to the right.



