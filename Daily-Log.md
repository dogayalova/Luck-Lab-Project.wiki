- 16/6: I began by answering the background questions provided by Joelle, which are designed to ensure a solid theoretical foundation for the project. Additionally, I created a GitHub wiki to organize and document the project plan, maintain a daily work log, and outline the expected timeline.

- 17/6: I completed the assignment, which included reviewing the theoretical foundations of AlphaFold2 and AlphaFold3. After finalizing my responses, I discussed them with Joelle. I also tested and successfully ran the code in the notebook titled AF3 raw output parsing.ipynb, focusing on the main domain (excluding extensions). Furthermore, we prepared a weekly work plan for the remainder of the internship.

- 23/6: I continued working on the AF3 raw output parsing code. While I was able to adjust the script for the test sample, adapting it to my local file system proved challenging. After discussing with Joelle, we decided that it would be more efficient for me to gain access to the lab's shared drive. This will allow me to continue modifying and testing the code directly within the original file system. Only a few lines of code need to be adjusted to include extended motifs, so this approach should streamline the process.

- 24/6: I checked the code for metrics and made sure I understood every block. Made some changes in both codes to test. Cloned the repo to local. Successfully pulled and pushed the changes I made on the code. Waiting for the lab computer to arrive to access the lab drive, so that I can try the code easily.

- 2/7: I successfully adjusted the code for raw parsing for the known_extension data. The code seems to run well and the outputs are as expected. I will arrange and clean the code, and then push the newest version to GitHub tomorrow. Also, will start with the metrics code tomorrow. However, there was a problem with the .tsv files of AF3 results. They seemed empty. This problem was reported to the necessary department, and we are waiting for a response. 


- 3/7: Cleaning and making the parsing code better. Cloned the repo to the lab computer and tried pulling and pushing. Also started editing a Google slide show, explaining what were the necessary changes in the code and why. 

- 4/7: I worked on the metrics code. 

- 11/7: I got the outputs from the metrics code, but skipped IPSAE metric and interactions. Started data exploration and QC. Wrote an R script to merge the excel tables of the AF3 sample output and the AF2 reference that is on the paper under supplementary materials (DATA SET EV4). Produced some plots comparing both data and added them on the slide. Calculated the absolute difference and percent differences between metrics. However, we still don't have data in the .tsv files so we are waiting for them to be updated. So the RMSD values are not perfect yet. Results will change when the data arrives. Added many plots to analyze and compare the data. 

- 15/7: I created the heatmap on R, on the same script. Also, investigated the extreme valued structures on ChimeraX to see if the RMSD values when ref is aligned to the sample gives bad results as the calculation code did. That way, we can find out if there is something wrong with the code or the structure is in fact not aligning well. Tomorrow, I will focus on searching for new binding pockets by comparing the RMSD values focusing only on the random minimal samples. 

- 16/7: I created mirrored bar plot for AF2 and AF3 comparison. Also, adjusted the code and pushed it to GitHub for random_minimal for alternative binding pocket exploration. Tomorrow, I will continue with viewing the predicted random_minimal structures on ChimeraX, with the solved structures (not first PDB ID but the second one, PDB ID random paired).  

- 21/7: I finally figured out the code for metrics_binding_pocket. I evaluated the RMSD values as RMSD>0.5 would indicate a different binding pocket.

- 22/7: I visualized all the classes of proteins that have RMSD value of backbone and domain bigger than 0.5 on PyMol, and inspected the binding sites of the motifs. 

