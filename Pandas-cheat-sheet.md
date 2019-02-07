### Data Frame - cleaning column names
    df.columns = df.columns.str.replace(r'\s+', '_') #This replaces ' ' with '_' in columns  

`df.columns` is of type `index` hence can be converted to string and cleaned up in a _chained_ fashion  

    df.columns = df.columns.str.replace('.', '_').str.replace('(','').replace(')','')
***
### Data Frame - Efficiently iterating over all rows
    for row in df.itertuples():
        print(f"{row.Col_1} : {row.Col_2}")
***

### Data Frame - Filtration
This [Stack Overflow Link](https://stackoverflow.com/a/46165056/1315171) has in-depth analysis with performance plotted in a great amount of detail. Here are a few convenient ways:-  

    df[df['col'] == val] # Slows down with df length
    df[df['col'].values == val] # np version scales up very well
    df.query('col == val') # Scales up well

***
### Data Frame - Update all the values of a particular column
![data frame before](https://github.com/zakir8251/Python_Examples/blob/master/df.PNG)  

    df['Name'] = df['Name'].str[:5]   #Strip name to 5 char s only
    df = df.assign(PassengerId = 420) #Update all Passenger's ID to 420 
    df['Survived'] = df['Survived'].apply(lambda x: 'Fortunate' if x==1 else 'Unfortunate')  

![data frame after](https://github.com/zakir8251/Python_Examples/blob/master/df_after.PNG)

***

### Data Frame - Delete/Insert column 
    df.drop(['col_name'], axis=1, inplace=True)
    df.insert(loc=3, column='col_name', value=new_col)

***

### Data Frame - Transform categorical features to numeric
    embarked_dummies = pd.get_dummies(df['Embarked'], prefix='Embarked@')
    embarked_dummies.head()
![data frame before](https://github.com/zakir8251/Python_Examples/blob/master/categorical_to_numeric.PNG)

    df = pd.merge(df, embarked_dummies, left_index=True, right_index=True).drop(['Embarked'], axis=1)
    df.head()
![data frame after](https://github.com/zakir8251/Python_Examples/blob/master/categorical_to_numeric_II.PNG)
***