```sql
-- 一、创建并选中数据库
CREATE DATABASE IF NOT EXISTS hospital_db;
USE hospital_db;

-- 二、基础表结构创建
-- 科室表
CREATE TABLE department (
    dept_id INT PRIMARY KEY AUTO_INCREMENT,
    dept_name VARCHAR(50) UNIQUE NOT NULL
);

-- 诊室表
CREATE TABLE clinic_room (
    room_id INT PRIMARY KEY AUTO_INCREMENT,
    room_number VARCHAR(20),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

-- 员工表
CREATE TABLE staff (
    staff_id INT PRIMARY KEY AUTO_INCREMENT,
    staff_name VARCHAR(50),
    role ENUM('医生','护士','行政'),
    dept_id INT,
    phone VARCHAR(20),
    title VARCHAR(50),
    status ENUM('在职','离职') DEFAULT '在职',
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

-- 医生表
CREATE TABLE doctor (
    doctor_id INT PRIMARY KEY,
    room_id INT,
    FOREIGN KEY (doctor_id) REFERENCES staff(staff_id),
    FOREIGN KEY (room_id) REFERENCES clinic_room(room_id)
);

-- 排班表
CREATE TABLE schedule (
    schedule_id INT PRIMARY KEY AUTO_INCREMENT,
    doctor_id INT,
    work_date DATE,
    time_period VARCHAR(20),
    FOREIGN KEY (doctor_id) REFERENCES doctor(doctor_id)
);

-- 患者表
CREATE TABLE patient (
    patient_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    gender ENUM('男','女'),
    phone VARCHAR(20),
    id_card VARCHAR(20) UNIQUE
);

-- 预约表
CREATE TABLE appointment (
    appoint_id INT PRIMARY KEY AUTO_INCREMENT,
    patient_name VARCHAR(50),
    dept_id INT,
    phone VARCHAR(20),
    arrive_time DATETIME,
    status ENUM('未到','已完成','已取消') DEFAULT '未到',
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

-- 就诊表
CREATE TABLE visit (
    visit_id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT,
    dept_id INT,
    room_id INT,
    doctor_id INT,
    visit_time DATETIME,
    status ENUM('就诊中','已完成') DEFAULT '就诊中',
    FOREIGN KEY (patient_id) REFERENCES patient(patient_id),
    FOREIGN KEY (dept_id) REFERENCES department(dept_id),
    FOREIGN KEY (room_id) REFERENCES clinic_room(room_id),
    FOREIGN KEY (doctor_id) REFERENCES doctor(doctor_id)
);

-- 缴费表
CREATE TABLE payment (
    pay_id INT PRIMARY KEY AUTO_INCREMENT,
    visit_id INT UNIQUE,
    total_fee DECIMAL(10,2),
    insurance_fee DECIMAL(10,2),
    self_fee DECIMAL(10,2),
    pay_time DATETIME,
    FOREIGN KEY (visit_id) REFERENCES visit(visit_id)
);

-- 三、初始化基础数据
-- 科室
INSERT INTO department (dept_name) VALUES
('内科'),('外科'),('儿科'),('骨科'),('眼科');

-- 诊室
INSERT INTO clinic_room (room_number, dept_id) VALUES
('101', 1),('102', 1),('201', 2),('301', 3),('401', 4),('501', 5);

-- 员工
INSERT INTO staff (staff_name, role, dept_id, phone, title) VALUES
('赵医生', '医生', 1, '13900000001', '主治医师'),
('钱医生', '医生', 1, '13900000010', '主治医师'),
('孙医生', '医生', 2, '13900000011', '副主任医师'),
('李医生', '医生', 2, '13900000100', '副主任医师'),
('周护士', '护士', 1, '13900000101', '护士'),
('吴管理员', '行政', NULL, '13900000110', '管理员');

-- 医生
INSERT INTO doctor (doctor_id, room_id) VALUES
(1, 1),(2, 2),(3, 3),(4, 4);

-- 排班
INSERT INTO schedule (doctor_id, work_date, time_period) VALUES
(1, '2026-01-02', '上午'),
(1, '2026-01-03', '下午'),
(2, '2026-01-02', '上午'),
(3, '2026-01-02', '下午');

-- 四、面向患者的功能
-- （1）网上预约
INSERT INTO appointment (patient_name, dept_id, phone, arrive_time)
VALUES ('张三', 1, '13900010000', '2026-01-02 09:00:00');

-- （2）到院登记患者
INSERT INTO patient (name, gender, phone, id_card)
VALUES ('张三', '男', '13900010000', '111');

INSERT INTO visit (patient_id, dept_id, room_id, doctor_id, visit_time)
VALUES (1, 1, 1, 1, NOW());

-- （3）预约转就诊
SELECT * FROM appointment
WHERE patient_name='张三' AND phone='13900010000' AND status='未到';

UPDATE appointment
SET status='已完成'
WHERE appoint_id=1;

INSERT INTO visit (patient_id, dept_id, room_id, doctor_id, visit_time)
SELECT p.patient_id, a.dept_id, 1, 1, NOW()
FROM appointment a
JOIN patient p ON a.patient_name=p.name
WHERE a.appoint_id=1;

-- （4）就诊结束缴费并离院
INSERT INTO payment (visit_id, total_fee, insurance_fee, self_fee, pay_time)
VALUES (1, 300.00, 180.00, 120.00, NOW());

UPDATE visit
SET status='已离院'
WHERE visit_id=1;

-- 五、面向前台的功能
-- （1）（2）（3）的功能和面向患者的功能的（2）（3）（4）的实现一样
-- （4）收费报表
SELECT DATE(pay_time) AS 日期, SUM(total_fee) AS 门诊收入
FROM payment
GROUP BY DATE(pay_time);

-- （5）查看当前就诊患者信息
SELECT p.name, d.dept_name, c.room_number, v.status
FROM visit v
JOIN patient p ON v.patient_id=p.patient_id
JOIN department d ON v.dept_id=d.dept_id
JOIN clinic_room c ON v.room_id=c.room_id
WHERE v.status='就诊中';

-- 六、管理人员功能
-- （1）新增排班
INSERT INTO schedule (doctor_id, work_date, time_period)
VALUES (4, '2026-01-03', '上午');

-- 修改排班
UPDATE schedule
SET time_period='下午'
WHERE schedule_id=1;

-- （2）统计收入
-- 按日期
SELECT DATE(pay_time), SUM(total_fee)
FROM payment
GROUP BY DATE(pay_time);

-- 按科室
SELECT d.dept_name, SUM(p.total_fee)
FROM payment p
JOIN visit v ON p.visit_id = v.visit_id
JOIN department d ON v.dept_id = d.dept_id
GROUP BY d.dept_name;

-- 按医生
SELECT s.staff_name, SUM(p.total_fee)
FROM payment p
JOIN visit v ON p.visit_id = v.visit_id
JOIN staff s ON v.doctor_id = s.staff_id
GROUP BY s.staff_name;

-- （3）查询患者详细信息
SELECT *
FROM patient
WHERE name='张三'
   OR phone='13900010000'
   OR id_card='111';

SELECT p.*, v.visit_time, v.status
FROM visit v
JOIN patient p ON v.patient_id=p.patient_id
WHERE v.room_id=1;

-- （4）查询员工信息
SELECT *
FROM staff
WHERE role='医生';

-- （5）修改员工信息
UPDATE staff
SET phone='13999990000', title='主任医师'
WHERE staff_id=1;
```