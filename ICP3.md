# 1. Create a class Employee and then do the following
**Create a data member to count the number of Employees**

**Create a constructor to initialize name, family, salary, department**

**Create a function to average salary**

**Create a Fulltime Employee class and it should inherit the properties of Employee class**

**Create the instances of Fulltime Employee class and Employee class and call their member functions.**

* In this I have created a Base class Employee and a child class Fulltime employee 
* created a variable for total employees as count_employee and Empty list for the salaries of the employee
* In the Base class I have created the init method which works as a constructor, here I passed some arguments to the init method
* using the self keyword I assigned name, family, salary, and department to the arguments
* defined the avg_sum to calculate the avg salary of employees
* created the objects or instances of the class for both employee and full-time employee
* using the instances called avg_sum() method for avg salary, data attributes, and class attributes  

![](https://github.com/saichandh25/pythonweek1/blob/master/Icp3/documentation/task1.PNG)

# 2. Web scrapingWrite a simple program that parse a Wiki page mentioned below and follow the instructions:https://en.wikipedia.org/wiki/Deep_learningPrint out the title of the pageFind all the links in the page (‘a’ tag)Iterate over each tag(above) then return the link using attribute "href" using getSave all the links in the file

* here I imported request and beatifulsoup modules 
* applied request.get method on given
* used pretiffy() method on the retrieved URL to view the HTML code with indentation
* used soup.title.string to get the title from HTML page as string without any tags
* soup.find_all('a') help in access the anchor tags in HTML code and assigned them the variable anchortag
* from the anchortag retrieved every link using for loop and get('href') methods 
* open a file with append mode and written the every href link to the file

                                      **File before running the code**

![](https://github.com/saichandh25/pythonweek1/blob/master/Icp3/documentation/file2%20screenshot.PNG)

                                                 **output**

![](https://github.com/saichandh25/pythonweek1/blob/master/Icp3/documentation/task2%20screenshot.PNG)

                                       **File after running the code**

![](https://github.com/saichandh25/pythonweek1/blob/master/Icp3/documentation/file2output%20screen%20shot.PNG)


**3. NumpyUsing NumPy create random vector of size 20having only floatin the range 1-20. Then reshape the array to 4by 5Then replace the max in each row by 0(axis=1)(you can NOT implement it via for loop)**

* imported numpy library as np
* using the numpy random.uniform method starting range from 1 to 20 created different float numbers
* reshaped the array to (4,5) matrix form using reshape method and round the decimal values to 2 digits
* using np.max method and assign axis=1 means rows got max value from every row
* using np.where(cond,value,array) changed the max value in every row to zero in array

![](https://github.com/saichandh25/pythonweek1/blob/master/Icp3/documentation/task3%20screenshot.PNG)