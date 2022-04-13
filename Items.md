# Project / Folder / Directory

Путь к каталогу в котором находится *.idea*.




# Scope

Тег для файла.
Один файл может входить во множество скопов.

Файловое представление shared-скопа в CLion:

*.idea/scopes/Unnamed.xml*

```xml
<component name="DependencyValidationManager">
  <scope name="Unnamed" pattern="file:My/File.txt" />
</component>
```




# Pattern

- ```file:your/path/to/file.txt```
- ```file[YOUR_ROOT_DIR_NAME]:your/path/dir/*```
- ```file[YOUR_ROOT_DIR_NAME]:your/path/dir//*``` - recursively

## Grammar

```
UnaryOperator -> !
BinaryOperator -> ||
BinaryOperator -> &&
Pattern -> String
Pattern -> (Pattern)
Pattern -> UnaryOperator Pattern
Pattern -> Pattern BinaryOperator Pattern
```




# *clusion

## Inclusion

Включение.

### File Inclusion

Путь к файлу.

- ```file:your/path/to/file.txt```
- ```file:myfile.txt```

### Directory Inclusion

Путь к каталогу.

- ```file[YOUR_ROOT_DIR_NAME]:*```
- ```file[YOUR_ROOT_DIR_NAME]:*/``` - recursively
- ```file[YOUR_ROOT_DIR_NAME]:your/path/dir/*```
- ```file[YOUR_ROOT_DIR_NAME]:your/path/dir//*``` - recursively

## Exclusion

Исключение.

### File Exclusion

- ```!file:your/path/to/file.txt```

### Directory Exclusion

- ```!file[YOUR_ROOT_DIR_NAME]:your/path/dir/*```
- ```!file[YOUR_ROOT_DIR_NAME]:your/path/dir//*``` - recursively




# Group

Множество включений/исключений.

- ```(file:my_file_1.txt||file:other.txt)```
- ```file[YOUR_ROOT_DIR_NAME]:MyFiles/*&&!file:MyFiles/Ignore.txt```
