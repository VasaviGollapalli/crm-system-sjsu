# crm-system-sjsu

A full-stack CRM (Customer Relationship Management) dashboard developed using **Django** and **ReactJS**. Built as part of coursework at **San Jose State University**.

## 🚀 Features

- Admin dashboard with modern UI
- Customer and order management
- Visual dashboards and charts
- REST API using Django
- Secure authentication
- Pagination and filtering

## 🛠 Tech Stack

- **Frontend:** ReactJS
- **Backend:** Django + Django REST Framework
- **Database:** SQLite (can be switched to MySQL/PostgreSQL)

## 📁 Project Structure

CRM-main/
├── backend/ # Django backend
│ ├── portal/ # Django app with views, models, serializers
│ └── backend/ # Django project settings
├── react-admin/ # React admin dashboard
│ └── test-admin/ # Frontend app


## ⚙️ How to Run

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate     # For Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

### Frontend

cd react-admin/test-admin
npm install
npm start

## 👩‍💻 Developer

**Vasavi Gollapalli**  
Full Stack Developer | React • Python • Django  
🔗 [GitHub Profile](https://github.com/VasaviGollapalli)




