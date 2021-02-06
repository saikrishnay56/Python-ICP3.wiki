Welcome to the Python-ICP3 wiki!
1. Create a class Employee and then do the following
•Create a data member to count the number of Employees
•Create a constructor to initialize name, family, salary, department
•Create a function to average salary
•Create a Fulltime Employee class and it should inherit the properties of Employee class
•Create the instances of Fulltime Employee class and Employee class and call their member functions.

Program Execution: class Employee:
    count = 0
    total_salary = 0
    total_average_salary = 0

    def __init__(self, name, family, salary, department):
        self.name = name
        self.family = family
        self.salary = salary
        self.department = department
        self.email = name + '.' + family + '@company.com'

        Employee.count += 1
        Employee.total_salary += self.salary

    def averageSalary(self):
        self.total_average_salary = Employee.total_salary / Employee.count
        print("The Employees Average salary is : ", self.total_average_salary)

    def fullname(self):
        return '{} {}'.format(self.name, self.family)
 Inheriting the Employee class
class FullTimeEmployee(Employee):
    # Redefining the full name function
    def fullname(self):
        return '{} {} {}'.format(self.name, self.family, self.department)
if __name__ == '__main__':

    emp_1 and emp_2 are  the instance created for Employee class
    emp_1 = Employee('John', 'B', 70000, 'Sales')
    emp_2 = Employee('William','M ', 110000, 'Management')
    # Fte_1 and Fte_2 are the instance created for FullTimeEmployee class
    Fte_1 = FullTimeEmployee('David', 'G', 95000, 'Developer')
    Fte_2 = FullTimeEmployee('Robert', 'F', 100000, 'Developer')
    # fullname = Employee()
    print(emp_1.name)
    print(emp_1.fullname())
    print("The count of the employees", Employee.count)
    # Inheriting the properties of employee class
    print(Fte_1.name)
    print(Employee.total_salary)
    emp_1.averageSalary()
    Fte_1.fullname()
    print("The full name of the Fte employee is :", Fte_1.fullname())
    print("The count of the employees is : ", Employee.count)

Here, I have taken Employee class and count, total salary and total average salary. Later then I initialize the name family salary and department. Where employee count +=1. Every time I take the new employee It increments by 1. And then average salary, where it depends on no of employees and total salary of all the employees. Later I have given the values to all the objects which I initialized. Here the output is 
Output:
John
John B
The count of the employees 4
David
375000
The Employees Average salary is :  93750.0
The full name of the Fte employee is : David G Developer
The count of the employees is :  4


2. Web scraping
Write a simple program that parse a Wiki page 
mentioned below and follow the instructions:
https://en.wikipedia.org/wiki/Deep_learning
•Print out the title of the page
•Find all the links in the page (‘a’ tag)
•Iterate over each tag(above) then return the link using attribute "href" using get
•Save all the links in the file

Program Execution: from bs4 import BeautifulSoup
import requests
import os

def searchInURL():

    source= "https://en.wikipedia.org/wiki/Deep_learning"
    response= requests.get(source).text
    soup= BeautifulSoup(response, "lxml")
    Printing the title
    wikititle =soup.title
    Title = soup.title.text
    print("Title is:",Title)

    # Writing results into a file
    with open("output1.html", "a") as file:
        file.write(str(Title))


    #looping through the all a tags
    for links in soup.find_all('a'):
        # fetching href's
        hrefs=links.get('href')
        with open("output1.html", "a") as file:
            file.write(str(hrefs))
            file.write("\n")
        print(hrefs)

if __name__== '__main__':
    #function call
    searchInURL()

Output: Title is: Deep learning - Wikipedia
None
#mw-head
#searchInput
/wiki/Student_approaches_to_learning
/wiki/Artificial_neural_network
/wiki/Machine_learning
/wiki/Data_mining
/wiki/Statistical_classification
/wiki/Cluster_analysis
/wiki/Regression_analysis
/wiki/Anomaly_detection
/wiki/Automated_machine_learning
/wiki/Association_rule_learning
/wiki/Reinforcement_learning
/wiki/Structured_prediction
/wiki/Feature_engineering
/wiki/Feature_learning
/wiki/Online_machine_learning
/wiki/Semi-supervised_learning
/wiki/Unsupervised_learning
https://vi.wikipedia.org/wiki/H%E1%BB%8Dc_s%C3%A2u
https://zh-yue.wikipedia.org/wiki/%E6%B7%B1%E5%BA%A6%E5%AD%B8%E7%BF%92
https://zh.wikipedia.org/wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0
https://www.wikidata.org/wiki/Special:EntityPage/Q197536#sitelinks-wikipedia
//en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License
//creativecommons.org/licenses/by-sa/3.0/
//foundation.wikimedia.org/wiki/Terms_of_Use
//foundation.wikimedia.org/wiki/Privacy_policy
//www.wikimediafoundation.org/
https://foundation.wikimedia.org/wiki/Privacy_policy
/wiki/Wikipedia:About
/wiki/Wikipedia:General_disclaimer
//en.wikipedia.org/wiki/Wikipedia:Contact_us
//en.m.wikipedia.org/w/index.php?title=Deep_learning&mobileaction=toggle_view_mobile
https://www.mediawiki.org/wiki/Special:MyLanguage/How_to_contribute
https://stats.wikimedia.org/#/en.wikipedia.org
https://foundation.wikimedia.org/wiki/Cookie_statement
https://wikimediafoundation.org/
https://www.mediawiki.org/

3.Numpy

Using NumPy create random vector of size 20 having only float in the range 1-20. 
Then reshape the array to 4 by 5
Then replace the max in each row by 0 (axis=1)
(you can NOT implement it via for loop)

Program Execution: import numpy as np

'''creating a  random vector of size 20 having only float in the range 1-20
np.random.randint(low=1, high=100, size=4, dtype)'''
vector = np.random.randint(1, 50, 20)
print("vector with random values and of size 15 having only float in the range 1-20")
print(vector)
 reshape the array to 4 by 5 array = np.reshape(row, column)
print("Reshaping the array to 4 by 5 ")
array = vector.reshape(4, 5)
print(array)
'''' replacing  the max in each row by 0
 where(condition, if true this value , false this value)
 numpy.amax(a, axis=None, out=None, keepdims=<no value>, initial=<no value>, where=<no value>)'''
array1 = np.where(array == np.amax(array, axis=1, keepdims=True), 0, array)
print("After replacing  the max in each row by 0")
print(array1)

Here range1-20, reshaping the array size 4 by 5. And then replacing the maximum value with 0. The matrix gets changed.
The below screenshot is the program code and output.


Output: vector with random values and of size 15 having only float in the range 1-20
[47 31 15  9  4 39 46  2 26 15 10 39 35 43  9  8 25 25 18 37]
Reshaping the array to 4 by 5 
[[47 31 15  9  4]
 [39 46  2 26 15]
 [10 39 35 43  9]
 [ 8 25 25 18 37]]
After replacing  the max in each row by 0
[[ 0 31 15  9  4]
 [39  0  2 26 15]
 [10 39 35  0  9]
 [ 8 25 25 18  0]]

Here Is the video link: https://drive.google.com/drive/u/1/folders/1twRr678uz32TCEvZ1SYckgQRbwtOl91S

I have learned from these class topics like class, web scraping and Numpy.
The challenges I faced during this programming is Numpy reshaping the array to 4 to 5 and replacing it with max value by each row in 0. 




