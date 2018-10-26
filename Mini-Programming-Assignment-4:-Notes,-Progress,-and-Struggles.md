I'll use this page to document the creation of Mini Programming Assignment 4.

## First commit

Started with importing the usual needed packages: time, numpy, pandas, etc.

I found a helpful GitHub link that just provided the code for setting up an array with US state abbreviations. Not a big deal, but super helpful to not have to write it out. Kind of thing I'd usually save myself, then forget I have.

## Second Commit

### Progress Notes

One of the things I came across working on the second commit was the following instruction:

"#Create a 'person' data structure (use arrays or lists or dictionary) that has first name, 
#last name, and address (address should be only two characters state e.g. IL, CA, AZ, TX etc.)."

I used my two sets and one list from earlier in my code to try the following:

    people = np.array([["FirstName", "LastName", "State"],
                     [firstNames, lastNames, states]])

    peopleDF = pd.DataFrame(people)

This didn't really work. The sets and lists ended up staying as their own objects in the pandas dataframe, so I was left with three columns but only a single row.

Next, I tried to create a dict using the zip function:

    dict(zip(firstNames,zip(lastNames,states)))

This ended up working much better:

    people = dict(zip(persons,zip(firstNames, lastNames,states)))
    peopleDF = pd.DataFrame.from_dict(people, orient = 'index')
    peopleDF.columns = ['First Name', 'Last Name', 'State']

### Commit Notes

Finished up through the data frame creation. Need to comment it out before I jump to next section

