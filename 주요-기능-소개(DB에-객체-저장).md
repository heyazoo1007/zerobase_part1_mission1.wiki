## 📌 saveWifi
### ✔️ DB에 객체 저장 

</br>

### 💻 code
<details>
<summary>WifiService.java - saveWifi</summary>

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


<details>
<summary>PublicWifiRequest.java</summary>

    @Getter
    @Setter
    public class PublicWifiRequest {
        String manageNo; // 관리번호
        String borough; // 자치구
        String wifiName; // 와이파이 명
        String streetAddress; //도로명 주소
        String detailAddress; // 상세 주소
        String floor; // 설치 위치(층)
        String typeOfInstall; // 설치 유형
        String companyOfInstall; // 설치기관
        String whichService; // 서비스 구분
        String typeOfNet; // 망종류
        String yearOfInstall; // 설치 년도
        String inOrOut; // 실내외 구분
        String wifiCondition; // wifi 접속환경
        Float LAT; // y좌표
        Float LNT; // x좌표
        String workTime; // 작업 일자

    @Builder
    public PublicWifiRequest(String manageNo, String borough, String wifiName, String streetAddress, String detailAddress, String floor, String typeOfInstall, String companyOfInstall, String whichService, String typeOfNet, String yearOfInstall, String inOrOut, String wifiCondition, Float LAT, Float LNT, String workTime) {
        this.manageNo = manageNo;
        this.borough = borough;
        this.wifiName = wifiName;
        this.streetAddress = streetAddress;
        this.detailAddress = detailAddress;
        this.floor = floor;
        this.typeOfInstall = typeOfInstall;
        this.companyOfInstall = companyOfInstall;
        this.whichService = whichService;
        this.typeOfNet = typeOfNet;
        this.yearOfInstall = yearOfInstall;
        this.inOrOut = inOrOut;
        this.wifiCondition = wifiCondition;
        this.LAT = LAT;
        this.LNT = LNT;
        this.workTime = workTime;
    }
}
</details>

</br>

----

## 📌 saveXY
### ✔️ 현재 위치 히스토리를 테이블에 저장

</br>

### 💻 code
<details>
<summary>WifiService.java - saveXY</summary>

    public void saveXY(HistoryRequest historyRequest) {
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

            String sql = "insert into history(x, y, created_time) " +
                    "values (?, ?, ?); ";

            preparedStatement = connection.prepareStatement(sql);
            preparedStatement.setFloat(1, historyRequest.getX());
            preparedStatement.setFloat(2, historyRequest.getY());
            preparedStatement.setString(3, String.valueOf(historyRequest.getCreatedTime()));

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
<details>
<summary>HistoryRequest.java</summary>
<pre><code>
@Getter
@Setter
public class HistoryRequest {
    private Float x;
    private Float y;
    private LocalDateTime createdTime;

    @Builder
    public HistoryRequest(Float x, Float y, LocalDateTime createdTime) {
        this.x = x;
        this.y = y;
        this.createdTime = createdTime;
    }
}
</pre></code>
</details>

</br>

----

## 📌 getHistoryList
### ✔️ 저장된 히스토리 값 리스트 조회 로직 구현

</br>

### 💻 code

<details>
<summary>WifiService - getHistoryList</summary>
<pre><code>
     public List<HistoryResponse> getHistoryList() {
        List<HistoryResponse> historyResponseDtoList = new ArrayList<>();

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

            String sql = "select * from history order by history_id desc";

            preparedStatement = connection.prepareStatement(sql);

            rs = preparedStatement.executeQuery();

            while (rs.next()) {
                HistoryResponse historyResponseDto = HistoryResponse.builder()
                        .id(rs.getInt("history_id"))
                        .x(rs.getFloat("x"))
                        .y(rs.getFloat("y"))
                        .createdTime(rs.getString("created_time"))
                        .build();

                historyResponseDtoList.add(historyResponseDto);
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
        return historyResponseDtoList;
    }
</pre></code>
</details>
<details>
<summary>HistoryRespone.java</summary>
<pre><code>
@Getter
@Setter
public class HistoryResponse {

    private Integer id;
    private Float x;
    private Float y;
    private String createdTime;

    @Builder
    public HistoryResponse(Integer id, Float x, Float y, String createdTime) {
        this.id = id;
        this.x = x;
        this.y = y;
        this.createdTime = createdTime;
    }
}
</pre></code>
</details>

</br>

----

## 📌 getDistanceFromPublicWifi
### ✔️ (현재 위치 ~ 각 wifi 위치) 거리 구하고 거리 테이블에 저장 로직 구현 - 거리 구하기 

</br>

### 💻 code
<details>
<summary>WifiSave - getDistanceFromPublicWifi</summary>

    // 입력된 x, y 값으로 모든 튜플과의 거리 계산해서 테이블에 저장하기
    public void getDistanceFromPublicWifi(GetDistanceFromPublicWifiRequest getDistanceFromPublicWifiRequest) {
        Float targetLAT = getDistanceFromPublicWifiRequest.getLAT();
        Float targetLNT = getDistanceFromPublicWifiRequest.getLNT();
        int count = 0;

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

            String sql = "select manage_no, lat, lnt from public_wifi ";

            preparedStatement = connection.prepareStatement(sql);

            rs = preparedStatement.executeQuery();
            while (rs.next() && count < 16300) {
                float lat = rs.getFloat("lat");
                float lnt = rs.getFloat("lnt");
                double distance = calculateDistance(targetLAT, targetLNT, lat, lnt);

                GetDistanceFromPublicWifiResponse getDistanceFromPublicWifiResponse = GetDistanceFromPublicWifiResponse.builder()
                        .distance(distance)
                        .manageNo(rs.getString("manage_no"))
                        .build();

                saveDistance(getDistanceFromPublicWifiResponse);
                count++;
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
<details>
<summary>GetDistanceFromPublicWifiRequest.java</summary>
<pre><code>
@Getter
@Setter
public class GetDistanceFromPublicWifiRequest {
    private Float LAT;
    private Float LNT;

    @Builder
    public GetDistanceFromPublicWifiRequest(Float LAT, Float LNT) {
        this.LAT = LAT;
        this.LNT = LNT;
    }
}
</pre></code>
</details>
<details>
<summary>GetDistanceFromPublicWifiResponse.java</summary>
<pre><code>
@Getter
@Setter
public class GetDistanceFromPublicWifiResponse {
    private Double distance;
    private String manageNo;

    @Builder
    public GetDistanceFromPublicWifiResponse(Double distance, String manageNo) {
        this.distance = distance;
        this.manageNo = manageNo;
    }
}
</pre></code>
</details>

</br>

----

## 📌 saveDistance
### ✔️ (현재 위치 ~ 각 wifi 위치) 거리 구하고 거리 테이블에 저장 로직 구현 - 저장 

</br>

### 💻 code
<details>
<summary>WifiSerivce - saveDistance</summary>

      public static void saveDistance(GetDistanceFromPublicWifiResponse getDistanceFromPublicWifiResponse) {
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

            String sql = "insert into distance(distance, manage_no) " +
                    "values (?, ?); ";

            preparedStatement = connection.prepareStatement(sql);
            preparedStatement.setDouble(1, getDistanceFromPublicWifiResponse.getDistance());
            preparedStatement.setString(2, getDistanceFromPublicWifiResponse.getManageNo());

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

<details>
<summary>GetDistanceFromPublicWifiResponse.java</summary>
<pre><code>
@Getter
@Setter
public class GetDistanceFromPublicWifiResponse {
    private Double distance;
    private String manageNo;

    @Builder
    public GetDistanceFromPublicWifiResponse(Double distance, String manageNo) {
        this.distance = distance;
        this.manageNo = manageNo;
    }
}
</pre></code>
</details>

</br>

----

## 📌 getClosest20
### ✔️ 거리 테이블, wifi 테이블 조인 후 asc해서 20개 리스트 반환하는 로직 구현

</br>

### 💻 code

<details>
<summary>WifiService - getClosest20</summary>

    // manage_no 같은 걸로 join 하면 될 듯
    public List<PublicWifiResponse> getClosest20() {
        List<PublicWifiResponse> publicWifiResponseDtoList = new ArrayList<>();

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

            String sql = "select d.distance, pw.* from public_wifi pw join distance d on d.manage_no = pw.manage_no order by d.distance limit 0, 20";

            preparedStatement = connection.prepareStatement(sql);

            rs = preparedStatement.executeQuery();

            while (rs.next()) {
                PublicWifiResponse publicWifiResponse = PublicWifiResponse.builder()
                        .distance(rs.getFloat("distance"))
                        .manageNo(rs.getString("manage_no"))
                        .borough(rs.getString("borough"))
                        .wifiName(rs.getString("wifi_name"))
                        .streetAddress(rs.getString("street_address"))
                        .detailAddress(rs.getString("detail_address"))
                        .floor(rs.getString("floor"))
                        .typeOfInstall(rs.getString("type_of_install"))
                        .companyOfInstall(rs.getString("company_of_install"))
                        .typeOfNet(rs.getString("type_of_net"))
                        .yearOfInstall(rs.getString("year_of_install"))
                        .inOrOut(rs.getString("in_or_out"))
                        .wifiCondition(rs.getString("wifi_condition"))
                        .LAT(rs.getFloat("lat"))
                        .LNT(rs.getFloat("lnt"))
                        .workTime(rs.getString("work_time"))
                        .build();

                publicWifiResponseDtoList.add(publicWifiResponse);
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
        return publicWifiResponseDtoList;
    }

    private static double calculateDistance(Float x1, Float y1, Float x2, Float y2) {
        double dy = Math.pow(Math.abs(y2 - y1), 2);
        double dx = Math.pow(Math.abs(x2 - x1), 2);

        return Math.sqrt(dx + dy);
    }
}

</details>
<details>
<summary>PublicWifiResponse.java</summary>
<pre><code>
@Getter
@Setter
public class HistoryResponse {

    private Integer id;
    private Float x;
    private Float y;
    private String createdTime;

    @Builder
    public HistoryResponse(Integer id, Float x, Float y, String createdTime) {
        this.id = id;
        this.x = x;
        this.y = y;
        this.createdTime = createdTime;
    }
}
</pre></code>
</details>