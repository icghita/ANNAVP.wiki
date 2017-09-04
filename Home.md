# Documentation
## Contents
1. Overview
2. How to use this software
3. Input and output files
4. UI

## 1. Overview

This software is based on the paper http://www.mdpi.com/1422-0067/17/10/1710 and the UI draws upon http://www.pnas.org/content/110/26/10598. It intends to use artificial neural networks to predict the efficiency of antibodies on different strains of viruses by analyzing the structure of their envelope protein.

## 2. How to use this software

Artificial neural networks are statistical methods of creating relationships between established patterns and then using those relationships to predict new patterns. This software uses two types of neural networks: feedforward neural networks and self organizing maps. A feedforward neural network requires two sets of data: an input dataset and a target dataset (also called an output), with each entry of the input having a corresponding target entry. After the feedforward neural network has been trained, it can receive a new entry and it will generate an output. A self organizing map requires only an input dataset and it will associate each entry with one of the "neurons" within it, some neurons containing more entries while others containing less. After it has been trained it can accept a new input entry and it will generate the number of the neuron with which the entry has been associated. 

## 3. Input and output files

The input file is a .fasta file and is used for both feedforward neural networks and self organizing maps. This file should store the envelope proteins of the virus strains that are analyzed. Fasta files store proteins by name and a char string which encodes the constituent aminoacids of the protein. Due to the nature of neural networks, the lengths of the entries in the Fasta files must be the same, otherwise, the length of the first entry will be taken as default and all other entries with different lengths will be ignored.
The output file is an excel (.csv) file and is used only for feedforward neural networks. This file should store values pertaining to the efficiency of antibodies against each virus strain, which is typically the I50 value (half maximal inhibitory concentration). The software will search by name strains of viruses in both the .fasta and the .csv file and, when a match is found, associate them with eachother for analysis. The first column should contain the names of virus strains. These names should be the same as those in the .fasta files, otherwise correspondence between the two sets of entries will not be established and such entries will be ignored. Further columns should consist in a header with the antibody name and the I50 values for each virus strain underneath. Any number of antibody columns is allowed.

![]([https://github.com/icghita/images/blob/master/excel_file.PNG])