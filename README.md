# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
#Developed by: Aafreen Jerome
#Register no: 26007104

#Program to find 1-Norm of a matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat = np.array(eval(input()))
ans = np.linalg.norm(mat,1)
norm_of_matrix = "{:.2f}".format(ans)
print(norm_of_matrix)

#Program to find 2-norm of a matrix.
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat= np.array(eval(input()))
ans= np.linalg.norm(mat,2)
Norm_of_matrix ="{:.2f}".format(ans)
print(Norm_of_matrix)


#Program to find the infinity of a matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat = np.array(eval(input()))
ans = np.linalg.norm(mat,np.inf)
print("{:.2f}".format(ans))





```
## Output:
### 1-Norm of a Matrix
<img width="1182" height="787" alt="Screenshot 2026-12-02 175007" src="https://github.com/user-attachments/assets/444b9e7e-2ace-415e-9bac-b022ac9860b9" />
### 2-Norm of a Matrix
<img width="937" height="818" alt="Screenshot 2026-12-02 175115" src="https://github.com/user-attachments/assets/3d6a0cd8-0572-41a3-98a6-a3acc736cec1" />
### Infinity Norm of a Matrix
<img width="837" height="772" alt="Screenshot 2026-12-02 175128" src="https://github.com/user-attachments/assets/0c21ef79-a7ee-41da-bd52-f99ae08774e0" />
## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
