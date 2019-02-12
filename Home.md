import mysql.connector
class train_information:
    def __init__(self,train_id,train_name,train_type):
        self.train_id =train_id
        self.train_name =train_name
        self.train_type = train_type

    def Addtrain_information(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

        #db = MySQLdb.connect("localhost", "root", "", "mvc")
        cursor = db.cursor()
        sql = "INSERT INTO train_information(train_id,train_name,train_type) VALUES(" + self.train_id +",'"+ self.train_name + "','" + (self.train_type) + "')"
        try:
            cursor.execute(sql)
            db.commit()
            return 1
        except:
            raise
            db.rollback()
            return 0

        db.close()

    def Showtrain_informationDetails(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

            # prepare a cursor object using cursor() method
        cursor = db.cursor()

            # Prepare SQL query to INSERT a record into the database.
        sql = "SELECT * FROM train_information"

        try:
                # Execute the SQL command
            cursor.execute(sql)
                # Fetch all the rows in a list of lists.
            results = cursor.fetchall()
                #            print results
            for row in results:
                train_id = row[0]
                train_name = row[1]
                train_type = row[2]
                print("\ntrain_id=%d, train_name=%s, train_type=%s\n" % (train_id, train_name, train_type))
        except:
            print("Error: unable to fecth data")

            # disconnect from server
            db.close()

            def Updatetrain_information(self):
                db = mysql.connector.connect(user='root', password='root', host='127.0.0.1', port='3306',
                                             database='online_train_ticket_booking')
                cursor = db.cursor()
                sql = "Updatetrain_information set train_name='" + self.train_name + "',train_type=" + (
                    self.train_type) + " where train_id=" + (self.train_id)
                try:
                    cursor.execute(sql)
                    db.commit()
                except:
                    raise
                    db.rollback()

                db.close()


