Document Processing

- Pdf to Text
    - input: file_name of pdf
    - output: list of strings corresponding to text chunks in the pdf
- Research Paper Pdf to Text 
    - input: file_name of pdf
    - output: string representing text of the research paper in sequential order (ie text should be read column by column if necessary)
- Research Paper Text to Features
    - input: text from a research paper
    - output: various extracted features (preliminary terms, data sets used and link, source code link, NN architecture details, etc.)
- Resume Parsing
    - input: pdf file name of a resume
    - output: dictionary of extracted information (eg. education, work history, GPA, etc.)
- Pdf to Latex
    - input: pdf file name
    - output: latex code which yields an approximation of the pdf
- Assignment Pdf Parsing
    - input: file name of a math course assignment/exam pdf with N questions
    - output: list of N images where each image corresponds to a unique question from the input