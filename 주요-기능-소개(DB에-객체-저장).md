## 📌 Save
### ✔️ DB에 객체 저장 

</br>

### 💻 code
<details>
<summary>WifiService.java</summary>
public class WifiService {

    public void saveWifi(PublicWifiRequest publicWifiRequest) {
        String url = "jdbc:mariadb://localhost:3306/testdb1";
        String dbUserId = "user";
        String dbPassword = "password";

        try {
            Class.forName("org.mariadb.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            throw new RuntimeException(e);
        }

        Connection connection = null;
        PreparedStatement preparedStatement = null;
        ResultSet rs = null;

        try {
            connection = DriverManager.getConnection(url, dbUserId, dbPassword);

            String sql = "insert into public_wifi(manage_no, borough, wifi_name, street_address, detail_address, floor, type_of_install, company_of_install, which_service, type_of_net, year_of_install, in_or_out, wifi_condition, lat, lnt, work_time) " +
                    "values (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?); ";

            preparedStatement = connection.prepareStatement(sql);
            preparedStatement.setString(1, publicWifiRequest.getManageNo());
            preparedStatement.setString(2, publicWifiRequest.getBorough());
            preparedStatement.setString(3, publicWifiRequest.getWifiName());
            preparedStatement.setString(4, publicWifiRequest.getStreetAddress());
            preparedStatement.setString(5, publicWifiRequest.getDetailAddress());
            preparedStatement.setString(6, publicWifiRequest.getFloor());
            preparedStatement.setString(7, publicWifiRequest.getTypeOfInstall());
            preparedStatement.setString(8, publicWifiRequest.getCompanyOfInstall());
            preparedStatement.setString(9, publicWifiRequest.getWhichService());
            preparedStatement.setString(10, publicWifiRequest.getTypeOfNet());
            preparedStatement.setString(11, publicWifiRequest.getYearOfInstall());
            preparedStatement.setString(12, publicWifiRequest.getInOrOut());
            preparedStatement.setString(13, publicWifiRequest.getWifiCondition());
            preparedStatement.setFloat(14, publicWifiRequest.getLAT());
            preparedStatement.setFloat(15, publicWifiRequest.getLNT());
            preparedStatement.setString(16, publicWifiRequest.getWorkTime());

            int affected = preparedStatement.executeUpdate();

            if (affected > 0) {
                System.out.println("저장 성공");
            } else {
                System.out.println("저장 실패");
            }
        } catch (SQLException e) {
            throw new RuntimeException(e);
        } finally { // 아래는 무조건 실행되어야 하므로
            try {
                if (rs != null && !rs.isClosed()) {
                    rs.close();
                }
            } catch (SQLException e) {
                throw new RuntimeException(e);
            }

            try {
                if (preparedStatement != null && !preparedStatement.isClosed()) {
                    preparedStatement.close();
                }
            } catch (SQLException e) {
                throw new RuntimeException(e);
            }

            try {
                if (connection != null && !connection.isClosed()) {
                    connection.close();
                }
            } catch (SQLException e) {
                throw new RuntimeException(e);
            }
        }
    }

</details>