# Significancia-de-variables-
En este trabajo, se observa si hay relación el sexo y los problemas sociales, por ejemplo, las mujeres por cuales son los problemas que muestran mas preocupación, de la misma forma con los hombres.

## Problemas sociales y significancia

[base_datos_problemas_sociales.xlsx](https://github.com/user-attachments/files/27491046/base_datos_problemas_sociales.xlsx)

## Ejecución

list.files()
library(readxl)

datos<-read_excel("base_datos_problemas_sociales.xlsx" )
View(datos)
summary(datos)

tab <- table(datos$Sexo, datos$`Problema principal`)
tab

chisq.test(tab)

prop_fila <- prop.table(tab, 1) * 100
prop_fila_df <- as.data.frame.matrix(round(prop_fila, 1))
prop_fila_df

prop_col <- prop.table(tab, 2) * 100
prop_col_df <- as.data.frame.matrix(round(prop_col, 1))
prop_col_df

## Resultados


> list.files()
 [1] "2201-Texto del artículo-6442-1-10-20150714.pdf"                                 
 [2] "Área que me gusta.docx"                                                         
 [3] "Autobiografía Andrea Montserrath Ledezma Chávez.docx"                           
 [4] "Base de datos de Robo.R"                                                        
 [5] "base_datos_problemas_sociales.xlsx"                                             
 [6] "bases de la significancia.Rhistory"                                             
 [7] "bases robos.RData"                                                              
 [8] "Curriculum Vitae-Montserrath Chavez.pdf"                                        
 [9] "diario de inglees.docx"                                                         
[10] "document.pdf"                                                                   
[11] "Ensayo Prospectiva y su función.docx"                                           
[12] "Ensayo Prospectiva_Montserrath.pdf"                                             
[13] "Entrevista Prospectiva.docx"                                                    
[14] "Entrevista Prospectiva.pdf"                                                     
[15] "grafica de barras con colores.pdf"                                              
[16] "Habilidades y Competencias que me sirven para un trabajo.pdf"                   
[17] "La profesionalización de influencers políticos.docx"                            
[18] "La profesionalización de influencers políticos.pdf"                             
[19] "leiras_2004_de_que_hablamos_cuando_hablamos_de_instituciones_informales (1).pdf"
[20] "Libro2.xlsx"                                                                    
[21] "Matriz profesional .pdf"                                                        
[22] "prospectiva_politica_guia_para_su_comprension_-y_practica_guillermina_baena.pdf"
[23] "recoleccion de datos de robos.R"                                                
[24] "significancia de variables.R"                                                   
[25] "Tabla delphi.pdf"                                                               
[26] "Trabajo numero 3, programacion R.R"                                             
> library(readxl)
> datos<-read_excel("base_datos_problemas_sociales.xlsx" )
> View(datos)
> summary(datos)
       ID             Sexo                Edad        Municipio         Problema principal Nivel de preocupación (1-10)
 Min.   :  1.00   Length:100         Min.   :18.00   Length:100         Length:100         Min.   : 1.00               
 1st Qu.: 25.75   Class :character   1st Qu.:30.75   Class :character   Class :character   1st Qu.: 3.00               
 Median : 50.50   Mode  :character   Median :43.50   Mode  :character   Mode  :character   Median : 5.00               
 Mean   : 50.50                      Mean   :43.57                                         Mean   : 5.23               
 3rd Qu.: 75.25                      3rd Qu.:57.00                                         3rd Qu.: 8.00               
 Max.   :100.00                      Max.   :70.00                                         Max.   :10.00               
> tab <- table(datos$Sexo, datos$`Problema principal`)
> tab
        
         Alumbrado público Baches Basura Contaminación Desempleo Falta de agua Inseguridad Robos Transporte público Vandalismo
  Hombre                 3      2      3             3         6             7           6     4                  4          5
  Mujer                  8      5     10             5         4             5           6     5                  6          3
> chisq.test(tab)

	Pearson's Chi-squared test

data:  tab
X-squared = 7.7643, df = 9, p-value = 0.5581

Aviso:
In chisq.test(tab) : Chi-squared approximation may be incorrect

> prop_fila <- prop.table(tab, 1) * 100
> prop_fila_df <- as.data.frame.matrix(round(prop_fila, 1))
> prop_fila_df
       Alumbrado público Baches Basura Contaminación Desempleo Falta de agua Inseguridad Robos Transporte público Vandalismo
Hombre                 7    4.7    7.0           7.0        14          16.3        14.0   9.3                9.3       11.6
Mujer                 14    8.8   17.5           8.8         7           8.8        10.5   8.8               10.5        5.3
> prop_col <- prop.table(tab, 2) * 100
> prop_col_df <- as.data.frame.matrix(round(prop_col, 1))
> prop_col_df
       Alumbrado público Baches Basura Contaminación Desempleo Falta de agua Inseguridad Robos Transporte público Vandalismo
Hombre              27.3   28.6   23.1          37.5        60          58.3          50  44.4                 40       62.5
Mujer               72.7   71.4   76.9          62.5        40          41.7          50  55.6                 60       37.5

#### Esto nos muestra que no hay una relación, entonces se  puede considerar una hipotesis nula. En la tabla de filas nos muesta que los hombres registran mayor preocupación en la falta de agua, mientras que las mujeres muestran preocupación en la basura. Por ultimo, en la tabla de columnas las mujeres tienden a tener más preocupacion que los hombres, sin embargo, en el caso de la inseguridad se muestra un 50/50.
