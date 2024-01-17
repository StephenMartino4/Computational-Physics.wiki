Welcome to the Computational-Physics wiki!
'''python
def lucky7(testvalue):
  """check if the input number is equal to 7 (and between 1 and 10)"""
  print(f"I think you entered {testvalue:.0f}")
  if testvalue>10:
    print("Invalid Entry, too high")
    return 99
  elif testvalue<1:
    print("Invalid Entry, too low")
    return -99
  elif testvalue == 7:
    print("lucky guess\n")
    return 1
  else:
    print("not correct - better luck next time!")
    return 0