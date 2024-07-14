# Initialize Project
In Visual Studio 2022 this project was initiated as a blank C++ project

Then create the first file by right-clicking the "Source Files" directory in the Solution Explorer and create a new C++ file (`WinMain.cpp`)

# Project Properties
![image](https://github.com/user-attachments/assets/c076f0ae-4128-4437-8533-85c3aeb09450)

- Right-click on the Project in the Solution Explorer and select "properties" to open this Properties window
- Then change the configuration to "All Configurations"

![image](https://github.com/user-attachments/assets/755ce1c8-83d1-405a-aeec-2aba1efeae05)
- Change the character set from Unicode to Multi-Byte [to remove issues](https://stackoverflow.com/questions/21834833/argument-of-type-const-char-is-incompatible-with-parameter-of-type-lpcwstr) with
`const char* is incompatible with lpcwstr`

## C++ Configurations
[General]

![image](https://github.com/user-attachments/assets/36f4ba1d-c1e0-4dda-b7a2-191945952bd3)
- Set the Multi-processor Compilation to Yes

[Optimization]

![image](https://github.com/user-attachments/assets/82525d51-c5f3-4558-b125-7e8cb72d0aad)
- Favor size or speed: Favor fast code

[Preprocessor]

![image](https://github.com/user-attachments/assets/9e7a62a4-6582-489e-830c-71b10ec87257)
- Make sure the release version has `NDEBUG` in its list of preprocessor switches

[Code Generation]
[Release]

![image](https://github.com/user-attachments/assets/bc6ec118-585a-4bb9-8ccb-11cd5fd31d82)


[Debug]

![image](https://github.com/user-attachments/assets/4f7744be-34be-45fe-a980-462abb83e49a)

- Statically link to runtime library so passing the executable to another frame they don't have to install Microsoft C++ Runtime

[All Configurations]

![image](https://github.com/user-attachments/assets/6a62e071-f3e3-47fe-a77e-1d00213bd1c2)
- Floating Point Model as Fast

[Language]

![image](https://github.com/user-attachments/assets/2934baf2-98ef-49b6-9f40-ef121a6ff73c)


## Linker
[System]

![image](https://github.com/user-attachments/assets/724c5e76-82f8-44f9-a798-6cab41884d64)
- Make Subsystem Windows because program is making a window