import streamlit as st
from pathlib import Path
import os

st.set_page_config(page_title="CRUD File Manager", page_icon="📁", layout="centered")

st.title("📁 CRUD File & Folder Manager")

# -----------------------------
# Helper Function
# -----------------------------
def get_all_items():
    p = Path(".")
    return list(p.rglob("*"))

# Sidebar
menu = st.sidebar.selectbox(
    "Choose Operation",
    [
        "Create File",
        "Read File",
        "Update File",
        "Delete File",
        "Rename File",
        "Create Folder",
        "Delete Folder",
    ],
)

# -----------------------------
# Display Existing Files/Folders
# -----------------------------
st.subheader("📂 Existing Files & Folders")

items = get_all_items()

if items:
    for index, item in enumerate(items):
        st.write(f"{index + 1}. {item}")
else:
    st.info("No files or folders found.")

# =========================================================
# CREATE FILE
# =========================================================
if menu == "Create File":

    st.header("📄 Create File")

    file_name = st.text_input("Enter file name")
    content = st.text_area("Enter file content")

    if st.button("Create File"):

        p = Path(file_name)

        if p.exists():
            st.error("FILE ALREADY EXISTS!")
        else:
            try:
                with open(file_name, "w") as file:
                    file.write(content)

                st.success("FILE CREATED SUCCESSFULLY!")

            except Exception as e:
                st.error(e)

# =========================================================
# READ FILE
# =========================================================
elif menu == "Read File":

    st.header("📖 Read File")

    file_name = st.text_input("Enter file name")

    if st.button("Read File"):

        p = Path(file_name)

        if p.exists():

            try:
                with open(file_name, "r") as file:
                    data = file.read()

                st.text_area("File Content", data, height=300)

            except Exception as e:
                st.error(e)

        else:
            st.error("FILE NOT FOUND!")

# =========================================================
# UPDATE FILE
# =========================================================
elif menu == "Update File":

    st.header("✏️ Update File")

    file_name = st.text_input("Enter file name")

    update_option = st.radio(
        "Choose Update Type",
        ["Overwrite Content", "Append Content"]
    )

    new_content = st.text_area("Enter new content")

    if st.button("Update File"):

        p = Path(file_name)

        if p.exists():

            try:

                if update_option == "Overwrite Content":
                    with open(file_name, "w") as file:
                        file.write(new_content)

                else:
                    with open(file_name, "a") as file:
                        file.write(new_content)

                st.success("FILE UPDATED SUCCESSFULLY!")

            except Exception as e:
                st.error(e)

        else:
            st.error("FILE DOES NOT EXIST!")

# =========================================================
# DELETE FILE
# =========================================================
elif menu == "Delete File":

    st.header("🗑️ Delete File")

    file_name = st.text_input("Enter file name")

    if st.button("Delete File"):

        p = Path(file_name)

        if p.exists():

            try:
                os.remove(p)
                st.success("FILE DELETED SUCCESSFULLY!")

            except Exception as e:
                st.error(e)

        else:
            st.error("FILE DOES NOT EXIST!")

# =========================================================
# RENAME FILE
# =========================================================
elif menu == "Rename File":

    st.header("🔄 Rename File")

    file_name = st.text_input("Enter current file name")
    new_file_name = st.text_input("Enter new file name")

    if st.button("Rename File"):

        p = Path(file_name)

        if p.exists():

            try:
                p.rename(new_file_name)
                st.success("FILE RENAMED SUCCESSFULLY!")

            except Exception as e:
                st.error(e)

        else:
            st.error("FILE NOT FOUND!")

# =========================================================
# CREATE FOLDER
# =========================================================
elif menu == "Create Folder":

    st.header("📁 Create Folder")

    folder_name = st.text_input("Enter folder name")

    if st.button("Create Folder"):

        p = Path(folder_name)

        if p.exists():
            st.error("FOLDER ALREADY EXISTS!")

        else:

            try:
                p.mkdir()
                st.success("FOLDER CREATED SUCCESSFULLY!")

            except Exception as e:
                st.error(e)

# =========================================================
# DELETE FOLDER
# =========================================================
elif menu == "Delete Folder":

    st.header("❌ Delete Folder")

    folder_name = st.text_input("Enter folder name")

    if st.button("Delete Folder"):

        p = Path(folder_name)

        if p.exists():

            try:
                p.rmdir()
                st.success("FOLDER DELETED SUCCESSFULLY!")

            except Exception as e:
                st.error(
                    "Folder may not be empty or another error occurred."
                )

        else:
            st.error("FOLDER NOT FOUND!")