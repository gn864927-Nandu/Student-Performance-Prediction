# Student-Performance-Prediction

import streamlit as st
from sklearn.tree import DecisionTreeClassifier

# Sample dataset
X = [
    [2, 50, 35],
    [3, 60, 40],
    [4, 65, 50],
    [5, 70, 55],
    [6, 75, 65],
    [7, 80, 70],
    [8, 90, 85],
    [9, 95, 90],
    [1, 40, 25],
    [10, 98, 95]
]

y = [
    "Needs Improvement",
    "Needs Improvement",
    "Needs Improvement",
    "Needs Improvement",
    "Good",
    "Good",
    "Good",
    "Good",
    "Needs Improvement",
    "Good"
]

# Train model
model = DecisionTreeClassifier()
model.fit(X, y)

# Streamlit application
st.title("Student Performance Prediction")

st.write("Enter student details to predict performance.")

study = st.number_input(
    "Study Hours Per Day", 0, 15, 5
)

attendance = st.number_input(
    "Attendance Percentage", 0, 100, 75
)

marks = st.number_input(
    "Previous Marks", 0, 100, 60
)

if st.button("Predict Performance"):

    result = model.predict(
        [[study, attendance, marks]]
    )

    if result[0] == "Good":
        st.success("Predicted Performance: Good")
    else:
        st.warning("Predicted Performance: Needs Improvement")

