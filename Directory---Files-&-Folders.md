### Get Initial Directory
`os.getcwd()` => 
- return type 'String', 
- return a current working directory

`os.path.exists(f'{initial_dir}\\Models')` =>
- return type 'Bool'
- Check path

## Example askopenfilename
```
model_path = filedialog.askopenfilename(initialdir=initial_dir_.__str__(), filetypes=[("Eğitim Dosyaları","*.h5")])
```