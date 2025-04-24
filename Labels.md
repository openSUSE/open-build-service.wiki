Labels feature aims to help maintainers manage their projects, requests and packages organize their work. It does so by introducing a set of objects that can be assigned to projects, packages and requests. Those objects are then displayed in lists and info boxes to signify certain properties of an object without having to delve deeper into it.

---

# [Labels](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/label.rb)
The model which represents maintainer assigned labels on a request or package. There is at most one label per template and request or package.

![Screenshot From 2025-04-24 11-52-45](https://github.com/user-attachments/assets/19fa7fa5-f75c-49fe-b06d-6342546a9aac)
![Screenshot From 2025-04-24 11-53-03](https://github.com/user-attachments/assets/912fb2d4-7e0b-47a5-af28-74018aaa8084)

Each contains the following information:
- Label Template
- Request or Package

The color and title are derived from the template, which can be modified later down the line, affecting the labels themselves.

## [Templates](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/label_template.rb)
The model which represents a list of assignable labels on a request or package. The templates are assigned to project, so they can only exist in that project. 

![Screenshot From 2025-04-24 11-54-21](https://github.com/user-attachments/assets/b7a3846f-9b40-4be0-80d0-6a3395235316)

Each contains the following information:
- Color
- Title
- Project

# [Global Labels](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/label_global.rb)
The model which represents maintainer assigned labels on a project. There is at most one label per template and project.

![Screenshot From 2025-04-24 11-53-23](https://github.com/user-attachments/assets/3f4b5ed8-2bd9-4ea5-b89a-0c9db1405205)

Each contains the following information:
- Global Label Template
- Project

The color and title are derived from the template, which can be modified later down the line, affecting the labels themselves.

## [Templates](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/models/label_template_global.rb)
The model which represents a list of assignable labels to a project. The templates are created globally, so there is one set of labels for the entire instance of OBS.

![Screenshot From 2025-04-24 11-54-02](https://github.com/user-attachments/assets/7c6d7367-cb1c-479b-ad3c-02a3fa991a37)

Each contains the following information:
- Color
- Title