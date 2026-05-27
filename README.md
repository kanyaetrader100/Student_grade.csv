# Student_grade.csv

Name = input("\n Please enter the students name \n")
Subject_one = input("\n Please enter the studenst first subject an the grade \n")
Subject_two = input("\n Please enter the studenst first subject an the grade \n")
Subject_three = input("\n Please enter the studenst first subject an the grade \n")

try:
   print(f"\n Student is {Name} \n")
except Exception as e:
    print("Please enter valid information")
finally:
    print("\n Thank you \n")
    
def get_grade(mark):
    mark = int(mark.split(":")[1])
    if mark >= 80:
        return "A"
    elif mark > 60:
        return "B"
    elif mark > 40:
        return "C"
    else:
        return "F - Failed"
    
print(f"Math grade: {get_grade(Subject_one)}")
print(f"English grade: {get_grade(Subject_two)}")
print(f"Afrikaans grade: {get_grade(Subject_three)}")

import pandas as pd

results = {
    "Name": [Name],
    "Math": [Subject_one],
    "English": [Subject_two],
    "Afrikaans": [Subject_three],
    "Math Grade": [get_grade(Subject_one)],
    "English Grade": [get_grade(Subject_two)],
    "Afrikaans Grade": [get_grade(Subject_three)]
}

df = pd.DataFrame(results)
df.to_csv("student_results.csv", index=False)
print("Results saved to student_results.csv ✅")
