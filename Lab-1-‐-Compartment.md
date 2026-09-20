<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OCI Compartment</h1><h2>1. What is a Compartment?</h2><p>A <strong>Compartment</strong> in Oracle Cloud Infrastructure (OCI) is a <strong>logical container used to organize and manage cloud resources</strong>.</p><p>In simple words:</p><blockquote><p><strong>A compartment is like a folder or room inside your OCI tenancy where you keep related cloud resources.</strong></p></blockquote><p>Resources such as:</p><ul><li><p>Compute Instances</p></li><li><p>Databases</p></li><li><p>Block Storage</p></li><li><p>Object Storage</p></li><li><p>VCNs</p></li><li><p>Load Balancers</p></li></ul><p>can be organized using compartments.</p><hr><h2>2. Simple Real-Life Example 🏢</h2><p>Imagine your <strong>OCI Tenancy is an office building</strong>.</p><p>Inside the building, there are different rooms:</p><pre><code class="language-text">              🏢 ABC COMPANY
                 TENANCY
                    │
       ┌────────────┼────────────┐
       │            │            │
       ▼            ▼            ▼
 Development      Testing     Production
    Room            Room          Room
</code></pre><p>In OCI:</p><pre><code class="language-text">Tenancy     = Building

Compartment = Room

Resources   = Things kept inside the room
</code></pre><p>For example:</p><pre><code class="language-text">Development Compartment
        │
        ├── Compute VM
        ├── Database
        └── Block Storage
</code></pre><p>So all resources used by the development team can be kept together.</p><hr><h2>3. Why Do We Need Compartments?</h2><p>Compartments help us:</p><ul><li><p>📁 <strong>Organize resources</strong></p></li><li><p>🔐 <strong>Control access</strong></p></li><li><p>👥 <strong>Separate teams</strong></p></li><li><p>🧪 <strong>Separate Dev, Test and Production environments</strong></p></li><li><p>💰 <strong>Track resource usage and cost</strong></p></li><li><p>🏗️ <strong>Create a proper cloud structure</strong></p></li></ul><p>Without compartments, hundreds of OCI resources could become difficult to manage.</p><hr><h2>4. Example of Compartments in a Company</h2><p>Suppose <strong>ABC Company</strong> is using OCI.</p><p>It may create:</p><pre><code class="language-text">ABC COMPANY TENANCY
        │
        ├── Network Compartment
        │      ├── VCN
        │      └── Load Balancer
        │
        ├── Development Compartment
        │      ├── Compute VM
        │      ├── Block Storage
        │      └── Database
        │
        ├── Testing Compartment
        │      ├── Test VM
        │      └── Test Database
        │
        └── Production Compartment
               ├── Application Server
               ├── Database
               └── Backup Storage
</code></pre><p>This keeps resources separated and organized.</p><hr><h2>5. Parent and Child Compartments</h2><p>A compartment can also contain <strong>another compartment</strong>.</p><p>The upper compartment is called the <strong>Parent Compartment</strong>.</p><p>The compartment created inside it is called a <strong>Child Compartment</strong>.</p><p>Example:</p><pre><code class="language-text">TENANCY
   │
   └── Production
          │
          ├── Web-Team
          │
          └── Database-Team
</code></pre><p>Here:</p><p><strong>Production</strong> = Parent Compartment</p><p><strong>Web-Team</strong> = Child Compartment</p><p><strong>Database-Team</strong> = Child Compartment</p><p>This creates a hierarchy and makes large cloud environments easier to manage.</p><hr><h2>6. Compartments and IAM Policies 🔐</h2><p>Compartments are very important for <strong>access control</strong>.</p><p>OCI policies can decide:</p><blockquote><p><strong>Who can do what in which compartment?</strong></p></blockquote><p>Example policy:</p><pre><code class="language-text">Allow group Developers to manage instance-family in compartment Development
</code></pre><h3>Meaning in simple English:</h3><p>The users belonging to the <strong>Developers group</strong> can manage compute-related resources inside the <strong>Development compartment</strong>.</p><p>Think of it like:</p><pre><code class="language-text">👤 User
   ↓
👥 Group
   ↓
📜 Policy
   ↓
📁 Compartment
   ↓
🖥️ Resources
</code></pre><hr><h2>7. Another Real-Life Example — School 🏫</h2><p>Suppose a school uses OCI.</p><p>The school could create:</p><pre><code class="language-text">School Tenancy
      │
      ├── Administration
      │
      ├── Student-App
      │
      ├── Website
      │
      └── Database
</code></pre><p>The school can then give different permissions to different teams.</p><p>For example:</p><p><strong>Website Team</strong> → Access Website Compartment</p><p><strong>Database Team</strong> → Access Database Compartment</p><p><strong>Admin Team</strong> → Access Administration Compartment</p><p>This improves organization and security.</p><hr><h2>8. Tenancy vs Compartment</h2>
Tenancy | Compartment
-- | --
Highest-level OCI environment | Logical container inside the tenancy
Represents the organization's OCI environment | Organizes resources
Contains compartments | Contains cloud resources and can contain child compartments
Think of it as a building | Think of it as a room

<hr><h2>9. Easy Memory Trick 🧠</h2><pre><code class="language-text">☁️ Oracle Cloud = City

🏢 Tenancy = Building

🚪 Compartment = Room

🖥️ Resource = Item inside the room

👤 User = Person

👥 Group = Team

📜 Policy = Rule / Permission
</code></pre><p>So remember:</p><blockquote><p><strong>Tenancy contains Compartments, and Compartments organize Resources.</strong></p></blockquote><hr><h2>10. Key Points to Remember</h2><ul><li><p>A compartment is a <strong>logical container</strong> in OCI.</p></li><li><p>Compartments exist within the <strong>tenancy hierarchy</strong>.</p></li><li><p>They help organize OCI resources.</p></li><li><p>Compartments can have <strong>parent-child relationships</strong>.</p></li><li><p>IAM policies can grant permissions for specific compartments.</p></li><li><p>They are commonly used to separate teams and environments such as <strong>Development, Testing and Production</strong>.</p></li><li><p>Good compartment design makes OCI easier to <strong>manage, secure and govern</strong>.</p></li></ul><hr><h2>One-Line Definition for Interview</h2><blockquote><p><strong>An OCI Compartment is a logical container within an OCI tenancy used to organize resources and control access through IAM policies.</strong></p></blockquote><h3>Quick Revision</h3><pre><code class="language-text">TENANCY
   ↓
COMPARTMENT
   ↓
RESOURCES

User → Group → Policy → Compartment → Resource
</code></pre></body></html><!--EndFragment-->
</body>
</html>

<img width="1448" height="1086" alt="ChatGPT Image Sep 21, 2026, 12_16_09 AM" src="https://github.com/user-attachments/assets/b4d09535-b7ef-4741-bcbe-480ff9e51c03" />


