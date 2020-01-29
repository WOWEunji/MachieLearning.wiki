1. NVIDIA DRIVER INSTALL

2. CUDA INSTALL

3. CUDNN INSTALL

4. ANACONDA DOWNLOAD AND INSTALL

   https://www.anaconda.com/distribution/

   ```  sh./{$download file}.sh```

5. Permission

   ``` chown -R {$pc_name} /home/kist/anaconda3 ```

6. conda virtualenv make

   ``` conda create -n pytorch python=3.7 ```

7. pytorch install

   ``` conda install pytorch torchvision cudatoolkit=10.0 -c python ```

8. Installation check

   ```python```

   ```import torch```

   ```torch.__version__```

   ```torch.version.cuda```


9. jupyter install
 
    ``` pip install jupyter ```


10. keras install

    ```pip install keras```


11. virtual kernel install

    ```pip install ipykernel```
 
    ``` python -m ipykernel install --user --name pytorch --display-name "pytorch"```

12. numpy matplotlib pillow install

    ``` pip isntall pillow matplotlib numpy```

13. pytorch activate
   ``` conda activate pytorch ```