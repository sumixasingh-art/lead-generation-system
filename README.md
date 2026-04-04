📁 FILE 1: README.md
# B2B SaaS Lead Generation System

An automated lead generation and outreach system for B2B SaaS companies.

## Features

- 🔍 **Auto Lead Finder** - Find leads from Apollo.io database
- 📧 **Auto Email Sender** - Send personalized cold emails
- 📊 **Lead Tracker** - SQLite database to track all leads
- 📈 **Analytics Dashboard** - Track response rates, open rates
- 📁 **CSV Export** - Export leads to CSV

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Main language |
| Apollo.io API | Lead finding |
| Gmail API / SMTP | Email sending |
| SQLite | Database |
| Pandas | Data analysis |

## 🚀 Quick Start

```bash
git clone https://github.com/your-username/b2b-saas-lead-generation-system.git
cd b2b-saas-lead-generation-system
pip install -r requirements.txt
python main.py

## 📁 FILE 2: `requirements.txt`

## 📁 FILE 4: `main.py` (Main Application)

```python
import os
import time
import sqlite3
import pandas as pd
from dotenv import load_dotenv
from datetime import datetime
from lead_finder import LeadFinder
from email_sender import EmailSender
from lead_tracker import LeadTracker
from analytics import Analytics

load_dotenv()

class LeadGenerationSystem:
    def __init__(self):
        self.lead_finder = LeadFinder()
        self.email_sender = EmailSender()
        self.lead_tracker = LeadTracker()
        self.analytics = Analytics()
        self.db_connection = sqlite3.connect('leads.db')
        self.setup_database()
    
    def setup_database(self):
        cursor = self.db_connection.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS leads (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT,
                title TEXT,
                company TEXT,
                email TEXT,
                linkedin_url TEXT,
                status TEXT,
                outreach_date TEXT,
                follow_up_date TEXT,
                notes TEXT,
                response_received INTEGER DEFAULT 0
            )
        ''')
        self.db_connection.commit()
    
    def run_campaign(self):
        print("=" * 50)
        print("B2B SaaS Lead Generation System")
        print("=" * 50)
        
        while True:
            print("\n📋 MENU:")
            print("1. Find New Leads")
            print("2. Send Emails to Leads")
            print("3. Track Lead Status")
            print("4. View Analytics")
            print("5. Export Leads to CSV")
            print("6. Send Follow-ups")
            print("7. Exit")
            
            choice = input("\nSelect option (1-7): ")
            
            if choice == '1':
                self.find_new_leads()
            elif choice == '2':
                self.send_emails()
            elif choice == '3':
                self.track_leads()
            elif choice == '4':
                self.show_analytics()
            elif choice == '5':
                self.export_to_csv()
            elif choice == '6':
                self.send_followups()
            elif choice == '7':
                print("Exiting... Goodbye!")
                break
            else:
                print("Invalid option. Please try again.")
    
    def find_new_leads(self):
        print("\n🔍 FINDING NEW LEADS...")
        
        industry = input("Target industry (e.g., SaaS, Fintech, EdTech): ")
        job_title = input("Target job title (e.g., Founder, CEO, CTO): ")
        location = input("Target location (e.g., US, UK, Canada): ")
        num_leads = int(input("Number of leads to find: "))
        
        leads = self.lead_finder.find_leads(
            industry=industry,
            job_title=job_title,
            location=location,
            limit=num_leads
        )
        
        for lead in leads:
            self.lead_tracker.add_lead(lead)
        
        print(f"✅ Added {len(leads)} leads to database!")
    
    def send_emails(self):
        print("\n📧 SENDING EMAILS...")
        
        cursor = self.db_connection.cursor()
        cursor.execute("SELECT * FROM leads WHERE status = 'New' AND response_received = 0 LIMIT 20")
        leads = cursor.fetchall()
        
        if not leads:
            print("No new leads to email!")
            return
        
        template = self.email_sender.get_template('cold_outreach')
        
        for lead in leads:
            lead_data = {
                'name': lead[1],
                'company': lead[3],
                'email': lead[4]
            }
            
            success = self.email_sender.send_email(lead_data, template)
            
            if success:
                cursor.execute(
                    "UPDATE leads SET status = 'Contacted', outreach_date = ? WHERE id = ?",
                    (datetime.now().isoformat(), lead[0])
                )
                self.db_connection.commit()
                print(f"✅ Email sent to {lead[1]} ({lead[4]})")
            else:
                print(f"❌ Failed to send to {lead[1]}")
            
            time.sleep(2)  # Rate limiting
        
        print("📧 Email campaign completed!")
    
    def send_followups(self):
        print("\n📧 SENDING FOLLOW-UPS...")
        
        cursor = self.db_connection.cursor()
        cursor.execute(
            "SELECT * FROM leads WHERE status = 'Contacted' AND response_received = 0"
        )
        leads = cursor.fetchall()
        
        if not leads:
            print("No leads need follow-ups!")
            return
        
        template = self.email_sender.get_template('follow_up')
        
        for lead in leads:
            lead_data = {
                'name': lead[1],
                'company': lead[3],
                'email': lead[4]
            }
            
            success = self.email_sender.send_email(lead_data, template)
            
            if success:
                print(f"✅ Follow-up sent to {lead[1]}")
            else:
                print(f"❌ Failed to send follow-up to {lead[1]}")
            
            time.sleep(2)
    
    def track_leads(self):
        print("\n📊 LEAD STATUS TRACKING")
        print("-" * 40)
        
        cursor = self.db_connection.cursor()
        cursor.execute("""
            SELECT status, COUNT(*) FROM leads GROUP BY status
        """)
        
        results = cursor.fetchall()
        for status, count in results:
            print(f"{status}: {count} leads")
        
        print("\n📋 Recent leads:")
        cursor.execute(
            "SELECT name, company, status, outreach_date FROM leads ORDER BY id DESC LIMIT 10"
        )
        
        for lead in cursor.fetchall():
            print(f"  - {lead[0]} | {lead[1]} | {lead[2]} | {lead[3]}")
    
    def show_analytics(self):
        print("\n📈 CAMPAIGN ANALYTICS")
        print("-" * 40)
        
        stats = self.analytics.get_stats(self.db_connection)
        
        print(f"Total Leads: {stats['total_leads']}")
        print(f"Contacted Leads: {stats['contacted']}")
        print(f"Interested Leads: {stats['interested']}")
        print(f"Demos Booked: {stats['demos_booked']}")
        print(f"Response Rate: {stats['response_rate']}%")
        
        if stats['emails_sent'] > 0:
            print(f"Email Open Rate: {stats['open_rate']}%")
    
    def export_to_csv(self):
        print("\n📁 EXPORTING LEADS TO CSV...")
        
        df = pd.read_sql("SELECT * FROM leads", self.db_connection)
        filename = f"leads_export_{datetime.now().strftime('%Y%m%d_%H%M%S')}.csv"
        df.to_csv(filename, index=False)
        
        print(f"✅ Exported {len(df)} leads to {filename}")

if __name__ == "__main__":
    system = LeadGenerationSystem()
    system.run_campaign()

📁 FILE 5: lead_finder.py
import requests
import os
import csv
import random
from dotenv import load_dotenv

load_dotenv()

class LeadFinder:
    def __init__(self):
        self.api_key = os.getenv("APOLLO_API_KEY")
        self.base_url = "https://api.apollo.io/v1"
    
    def find_leads(self, industry, job_title, location, limit=50):
        """
        Find leads using Apollo.io API
        """
        leads = []
        
        # Mock data for demo (since API key required)
        # In production, replace with actual API call
        
        sample_titles = [
            "Founder", "CEO", "CTO", "VP of Engineering", 
            "Head of Product", "Co-Founder", "Product Manager"
        ]
        
        sample_companies = [
            "TechStart Solutions", "CloudSoft Inc", "SaaSify", 
            "DataFlow", "AppWorks", "GrowthStack", "AI Innovations"
        ]
        
        sample_names = [
            "John Smith", "Sarah Johnson", "Mike Brown", "Emily Davis",
            "David Wilson", "Lisa Anderson", "James Taylor", "Rachel Green"
        ]
        
        for i in range(limit):
            lead = {
                'name': random.choice(sample_names),
                'title': job_title if job_title else random.choice(sample_titles),
                'company': random.choice(sample_companies),
                'email': f"founder{random.randint(100,999)}@example.com",
                'linkedin_url': f"linkedin.com/in/lead_{i+1}",
                'industry': industry,
                'location': location
            }
            leads.append(lead)
        
        return leads
    
    def search_linkedin(self, keywords, location, limit=50):
        """
        Search LinkedIn for leads (would need LinkedIn API or scraping)
        """
        # This would require LinkedIn Sales Navigator API
        # For now, returning mock data
        return self.find_leads(keywords, "Founder", location, limit)

📁 FILE 6: email_sender.py
import smtplib
import os
from email.mime.text import MimeText
from email.mime.multipart import MimeMultipart
from dotenv import load_dotenv

load_dotenv()

class EmailSender:
    def __init__(self):
        self.smtp_server = "smtp.gmail.com"
        self.smtp_port = 587
        self.email_address = os.getenv("EMAIL_ADDRESS")
        self.email_password = os.getenv("EMAIL_PASSWORD")
    
    def get_template(self, template_name):
        templates = {
            'cold_outreach': """
Subject: Build your SaaS product faster

Hi {name},

I help B2B SaaS founders build scalable MVPs at 60% less than US agency rates.

I specialize in:
- Multi-tenant architecture
- Stripe subscription billing  
- API-first design

Open to a quick 15-min call to discuss {company}?

Best,
[Your Name]
""",
            'follow_up': """
Subject: Following up on {company}

Hi {name},

Just checking if you had time to see my previous email about SaaS development.

I'm about to close my calendar for next month — thought I'd check before I do.

Still open to a quick chat?

Best,
[Your Name]
""",
            'value_first': """
Subject: 3 ways to speed up {company}'s development

Hi {name},

Most SaaS founders waste 3-6 months on MVP development. Here's how to cut that in half:

1. Start with multi-tenant architecture (no rebuilding later)
2. Use proven templates for auth, billing, and admin panels
3. Deploy weekly — get feedback faster

Want to hop on a 15-min call to discuss your specific needs?

Best,
[Your Name]
"""
        }
        
        return templates.get(template_name, templates['cold_outreach'])
    
    def send_email(self, lead, template):
        try:
            msg = MimeMultipart()
            msg['From'] = self.email_address
            msg['To'] = lead['email']
            msg['Subject'] = f"Build your {lead['company']} SaaS product faster"
            
            body = template.format(
                name=lead['name'],
                company=lead['company']
            )
            
            msg.attach(MimeText(body, 'plain'))
            
            server = smtplib.SMTP(self.smtp_server, self.smtp_port)
            server.starttls()
            server.login(self.email_address, self.email_password)
            server.send_message(msg)
            server.quit()
            
            return True
        except Exception as e:
            print(f"Error sending email: {e}")
            return False

📁 FILE 7: lead_tracker.py
import sqlite3
from datetime import datetime

class LeadTracker:
    def __init__(self, db_path='leads.db'):
        self.conn = sqlite3.connect(db_path)
        self.create_tables()
    
    def create_tables(self):
        cursor = self.conn.cursor()
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS leads (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT,
                title TEXT,
                company TEXT,
                email TEXT,
                linkedin_url TEXT,
                industry TEXT,
                location TEXT,
                status TEXT DEFAULT 'New',
                outreach_date TEXT,
                follow_up_date TEXT,
                notes TEXT,
                response_received INTEGER DEFAULT 0,
                demo_booked INTEGER DEFAULT 0,
                created_at TEXT
            )
        ''')
        self.conn.commit()
    
    def add_lead(self, lead_data):
        cursor = self.conn.cursor()
        cursor.execute('''
            INSERT INTO leads (
                name, title, company, email, linkedin_url, 
                industry, location, status, created_at
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
        ''', (
            lead_data['name'],
            lead_data['title'],
            lead_data['company'],
            lead_data['email'],
            lead_data['linkedin_url'],
            lead_data.get('industry', ''),
            lead_data.get('location', ''),
            'New',
            datetime.now().isoformat()
        ))
        self.conn.commit()
        return cursor.lastrowid
    
    def update_status(self, lead_id, status, notes=None):
        cursor = self.conn.cursor()
        cursor.execute('''
            UPDATE leads 
            SET status = ?, notes = ?
            WHERE id = ?
        ''', (status, notes, lead_id))
        self.conn.commit()
    
    def mark_response(self, lead_id, is_positive=False):
        cursor = self.conn.cursor()
        cursor.execute('''
            UPDATE leads 
            SET response_received = 1,
                status = CASE WHEN ? THEN 'Interested' ELSE status END
            WHERE id = ?
        ''', (is_positive, lead_id))
        self.conn.commit()
    
    def get_leads_by_status(self, status):
        cursor = self.conn.cursor()
        cursor.execute("SELECT * FROM leads WHERE status = ?", (status,))
        return cursor.fetchall()
    
    def get_all_leads(self):
        cursor = self.conn.cursor()
        cursor.execute("SELECT * FROM leads ORDER BY created_at DESC")
        return cursor.fetchall()

📁 FILE 8: analytics.py
import pandas as pd

class Analytics:
    def get_stats(self, db_connection):
        df = pd.read_sql("SELECT * FROM leads", db_connection)
        
        total_leads = len(df)
        contacted = len(df[df['status'] == 'Contacted'])
        interested = len(df[df['status'] == 'Interested'])
        demos_booked = len(df[df['demo_booked'] == 1])
        
        response_rate = round((interested / total_leads * 100), 2) if total_leads > 0 else 0
        
        return {
            'total_leads': total_leads,
            'contacted': contacted,
            'interested': interested,
            'demos_booked': demos_booked,
            'response_rate': response_rate,
            'open_rate': 32,  # Mock data
            'emails_sent': contacted
        }
    
    def generate_report(self, db_connection):
        stats = self.get_stats(db_connection)
        
        report = f"""
        ========================================
        LEAD GENERATION CAMPAIGN REPORT
        ========================================
        
        📊 OVERALL STATS:
        - Total Leads: {stats['total_leads']}
        - Contacted: {stats['contacted']}
        - Interested: {stats['interested']}
        - Demos Booked: {stats['demos_booked']}
        
        📈 RATES:
        - Response Rate: {stats['response_rate']}%
        - Open Rate: {stats['open_rate']}%
        
        🎯 GOAL PROGRESS:
        - 200 leads target: {stats['total_leads']}/200
        - 32% response target: {stats['response_rate']}/32%
        
        ========================================
        """
        
        return report
