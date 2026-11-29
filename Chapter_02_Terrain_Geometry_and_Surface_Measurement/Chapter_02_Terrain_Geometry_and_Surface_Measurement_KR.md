**Volume 12. Terrain Conditions and Wheel Ground Mechanics**

# 02. Terrain Geometry and Surface Measurement

## 02.01 Terrain Height Profiles and Surface Geometry

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 높이 프로파일(Terrain Height Profile)과 표면 형상(Surface Geometry)은 불균일한 지면에서 운용되는 자율이동로봇(Autonomous Mobile Robot, AMR)의 이동 성능(Mobility Performance)을 평가하는 데 필요한 기본적인 기하학적 정보를 제공한다. 지형 표면(Terrain Surface)은 단순히 개별 장애물이 존재하는 평면이 아니라, 고도(Elevation), 방향(Orientation), 곡률(Curvature), 국부적 불규칙성(Local Irregularity)이 바퀴 접촉(Wheel Contact), 차체 지상고(Chassis Ground Clearance), 서스펜션 운동(Suspension Motion), 차량 안정성(Vehicle Stability)에 영향을 미치는 연속적 또는 불연속적인 공간 구조이다.

지형 높이 프로파일(Terrain Height Profile)은 지정된 수평 방향을 따라 지면의 수직 고도 변화를 나타낸다. 가장 단순한 형태에서는 z = h(x)로 표현하며, 여기서 x는 수평 거리(Horizontal Distance)를, z는 기준면(Reference Datum)에 대한 표면 고도(Surface Elevation)를 의미한다. 이러한 1차원 표현(One-Dimensional Representation)은 계획된 주행 궤적(Planned Trajectory)을 따라 바퀴 운동을 분석하고, 국부적인 높이 변화를 식별하며, 이동로봇에 요구되는 기하학적 조건을 추정하는 데 유용하다.

보다 완전한 지형 분석(Terrain Analysis)을 위해 지면은 z = h(x,y) 형태의 2차원 높이 함수(Two-Dimensional Height Function)로 표현된다. 이 수식은 종방향(Longitudinal Direction)과 횡방향(Lateral Direction)의 고도 변화를 모두 설명하며, 단일 프로파일로 표현하기 어려운 지형 특성을 평가할 수 있도록 한다. 대표적인 예로 비대칭 함몰부(Asymmetric Depression), 대각선 능선(Diagonal Ridge), 국부적인 돌출부(Localized Bump), 좌우 바퀴 경로에서 서로 다른 수직 변위를 발생시키는 불균일한 지면 등이 있다.

좌표 기준계(Coordinate Reference System)의 선택은 일관된 지형 측정(Terrain Measurement)을 위해 필수적이다. 국부 지형 좌표(Local Terrain Coordinates)는 일반적으로 측정 영역에 정렬된 수평축과 알려진 기준면에 대한 수직축을 사용하여 정의한다. 이동로봇에서는 이러한 좌표계를 차량 중심 좌표계(Vehicle-Centered Frame)로 변환할 수 있으며, 이를 통해 바퀴 위치(Wheel Position), 차체 자세(Chassis Orientation), 의도된 주행 방향(Travel Direction)을 기준으로 지형 고도를 해석할 수 있다.

지형 형상(Terrain Geometry)은 서로 다른 기하학적 특성이 차량 거동(Vehicle Behavior)의 다양한 측면에 영향을 미치므로 여러 공간 규모(Spatial Scale)에서 분석해야 한다. 대규모 고도 변화(Large-Scale Elevation Change)는 전체 경로의 경사와 등판 요구조건을 결정하며, 중간 규모의 기복(Medium-Scale Undulation)은 서스펜션 관절 운동(Suspension Articulation)과 하중 재분배(Load Redistribution)에 영향을 준다. 작은 표면 불규칙성(Small-Scale Surface Irregularity)은 바퀴 진동(Wheel Vibration), 국부 접촉 조건(Local Contact Condition), 타이어 변형(Tire Deformation)에 영향을 미친다.

종방향 지형 프로파일(Longitudinal Terrain Profile)은 차량 주행 방향에 따른 고도 변화를 설명한다. 이러한 프로파일은 오르막 전이 구간(Uphill Transition), 내리막 전이 구간(Downhill Transition), 볼록한 능선(Convex Crest), 오목한 골짜기(Concave Valley)를 식별하는 데 중요하다. 지형 프로파일 형상과 차량 축간거리(Wheelbase)의 관계는 여러 바퀴가 고도 변화를 어떻게 경험하는지를 결정한다. 따라서 동일한 지형에서도 축간거리가 다른 로봇은 상당히 다른 차체 응답(Chassis Response)을 나타낼 수 있다.

횡방향 지형 프로파일(Lateral Terrain Profile)은 차량 운행 통로의 폭 방향에 따른 고도 차이를 나타낸다. 이러한 차이는 차량 롤 자세(Roll Orientation)와 좌우 바퀴 사이의 수직하중(Normal Force) 분포에 영향을 미친다. 주행 방향으로 비교적 평탄하게 보이는 표면이라도 횡방향으로는 상당한 불규칙성을 포함할 수 있다. 이러한 조건은 특히 차폭이 넓은 차량(Wide Vehicle), 무게중심이 높은 적재물(Elevated Payload), 안정성 한계(Stability Limit)에 근접하여 운행하는 다륜 플랫폼(Multiwheel Platform)에서 중요하다.

지형 프로파일의 국부 경사(Local Slope)는 고도의 1차 공간 미분(First Spatial Derivative)을 통해 계산할 수 있다. 종방향 프로파일에서 경사각(Slope Angle)은 θ = arctan(dh/dx)로 표현된다. 이 관계는 국부적인 기울기를 기하학적으로 측정하는 방법을 제공하지만, 실제 계산에는 이산 수치 미분(Discrete Numerical Differentiation)이 필요하다. 결과적으로 경사 추정(Slope Estimation)은 측정 간격(Measurement Spacing), 필터링(Filtering), 고도 변화가 평가되는 공간 구간(Spatial Interval)에 따라 달라진다.

표면 곡률(Surface Curvature)은 거리에 따라 지형 경사가 어떻게 변화하는지를 설명하며, 고도와 경사만으로는 얻을 수 없는 추가 정보를 제공한다. 1차원 프로파일에서 곡률은 κ = h\'\'(x)/[1 + h\'(x)²]\^(3/2)로 표현할 수 있다. 곡률이 큰 영역(High-Curvature Region)은 표면 방향이 급격하게 변화하는 구간을 의미하며, 급격한 바퀴 운동이나 국부적인 차체 간섭(Chassis Interference)을 발생시킬 수 있다. 따라서 곡률은 추가적인 이동 성능 분석이 필요한 기하학적 전이 구간을 식별하는 데 유용하다.

볼록 지형(Convex Terrain)은 지면이 높은 능선이나 바깥쪽으로 돌출된 전이 형상을 형성하는 경우에 나타난다. 이러한 지형에서는 차량이 능선을 가로지를 때 차체 아래의 지상고(Ground Clearance)가 감소하여 차체 접촉(Chassis Contact) 위험이 발생할 수 있다. 오목 지형(Concave Terrain)은 지면이 함몰부나 골짜기를 형성하는 경우이며, 서스펜션 관절 운동 요구량(Suspension Articulation Demand)을 증가시키고 바퀴 하중(Wheel Load)을 변화시킬 수 있다. 두 조건 모두 개별 바퀴 치수보다 전체 차량 형상을 고려해야 한다.

표면 형상(Surface Geometry)은 일반적으로 규칙적 또는 불규칙한 간격으로 수집한 이산 고도 측정값(Discrete Elevation Measurement)을 이용하여 재구성한다. 디지털 고도 모델(Digital Elevation Model, DEM)은 정의된 공간 격자(Spatial Grid)에 지형 높이를 저장하며, 삼각형 표면 표현(Triangulated Surface Representation)은 측정 지점을 연결하여 연속적인 형상을 근사한다. 각 표현 방식은 보간(Interpolation)과 표면 연속성(Surface Continuity)에 관한 가정을 포함하며, 이러한 가정은 날카로운 모서리, 좁은 틈, 급격한 높이 변화가 존재할 때 중요해진다.

지형 측정의 공간 해상도(Spatial Resolution)는 신뢰성 있게 표현할 수 있는 최소 기하학적 특성의 크기를 결정한다. 거친 격자(Coarse Grid)는 완만한 경사를 표현하는 데 충분할 수 있지만, 좁은 능선, 작은 포트홀(Pothole), 급격한 표면 불연속성(Surface Discontinuity)을 포착하지 못할 수 있다. 해상도를 높이면 기하학적 세부 정보가 개선되지만 저장 용량, 처리 요구량, 측정 잡음(Measurement Noise)에 대한 민감도도 증가한다. 따라서 해상도는 바퀴 치수, 차량 지상고, 분석 목적에 따라 선택해야 한다.

지형 프로파일은 측량 장비(Surveying Instrument), 레이저 스캐너(Laser Scanner), 깊이 카메라(Depth Camera), 구조광 시스템(Structured-Light System), 접촉식 측정 장비(Contact-Based Measurement Equipment)를 이용하여 획득할 수 있다. 측정 기술의 선택은 요구 정확도(Required Accuracy), 지형 접근성(Terrain Accessibility), 환경 조건(Environmental Condition), 운용 규모(Operational Scale)에 따라 달라진다. 센서 종류와 관계없이 원시 측정값(Raw Measurement)은 기하학적 특성을 비교하거나 차량 이동 성능 계산에 사용하기 전에 일관된 좌표계로 변환해야 한다.

원시 지형 측정값에는 잡음(Noise), 누락된 관측값(Missing Observation), 고립된 이상치(Isolated Outlier)가 포함되는 경우가 많다. 이러한 결함은 인위적인 돌출부나 함몰부를 생성하여 경사 및 곡률 추정 결과를 왜곡할 수 있다. 필터링(Filtering)과 보간(Interpolation)은 측정 프로파일의 활용성을 높일 수 있지만, 과도한 평활화(Excessive Smoothing)는 실제 장애물을 제거할 위험이 있다. 신뢰할 수 있는 처리 절차는 바퀴-지면 상호작용(Wheel-Ground Interaction)에 중요한 형상을 보존하면서 측정 오류와 실제 표면 특성을 구분해야 한다.

지형 형상(Terrain Geometry)과 바퀴 형상(Wheel Geometry)의 관계는 이동 성능 공학(Mobility Engineering)의 핵심 요소이다. 바퀴는 유한한 반지름(Finite Radius)을 가지므로 모든 작은 고도 변화를 정확히 따라가지 않으며, 기하학적 필터링 효과(Geometric Filtering Effect)가 발생한다. 실제 바퀴 중심 궤적(Wheel-Center Trajectory)은 바퀴 반지름과 접촉 표면의 형상에 따라 달라진다. 따라서 지형 프로파일만으로는 차량 운동을 완전히 설명할 수 없으며, 접촉하는 바퀴의 형상을 분석에 포함해야 한다.

강체 바퀴 기하학적 근사(Rigid-Wheel Geometric Approximation)에서는 바퀴 중심과 실제 접촉점(Active Contact Point) 사이의 거리가 바퀴 반지름과 같아야 한다. 바퀴가 돌출부나 단차에 접근하면 접촉 위치가 변화하고, 바퀴 중심 궤적은 측정된 지면 프로파일과 상당히 달라질 수 있다. 일반적으로 큰 바퀴는 작은 기하학적 장애물의 상대적 영향을 줄이지만, 실제 통과 성능(Traversal Performance)은 견인력(Traction), 가용 토크(Available Torque), 하중(Loading), 차량 구성(Vehicle Configuration)에 의해서도 결정된다.

지형 형상과 여러 바퀴 위치 사이의 상호작용은 추가적인 복잡성을 발생시킨다. 4륜 또는 6륜 로봇은 서로 다른 접촉 위치에서 각기 다른 고도를 경험하며, 이로 인해 피치(Pitch), 롤(Roll), 서스펜션 변위(Suspension Displacement)가 동시에 발생할 수 있다. 결과적인 차량 자세(Vehicle Posture)는 바퀴 간격(Wheel Spacing), 서스펜션 구속조건(Suspension Constraint), 차체 관절 구조(Chassis Articulation), 지형 형상에 따라 달라진다. 따라서 단일 지형 높이 값만으로는 다륜 차량의 운용 조건을 충분히 설명할 수 없다.

지형 표면 형상(Terrain Surface Geometry)은 로봇 차체 아래에서 확보할 수 있는 지상고(Ground Clearance)에도 영향을 미친다. 평탄한 기준면에서 측정한 지상고가 실제 지형 통과 중 발생하는 최소 지상고(Minimum Ground Clearance)를 의미하지는 않는다. 볼록한 지형, 고립된 돌출부, 불균일한 바퀴 지지 조건은 차체와 지면 사이의 간격을 감소시킬 수 있다. 따라서 지상고 분석(Clearance Analysis)은 예상 이동 과정 전체에서 지형 표면과 차량 하부 구조(Vehicle Underside)의 상대적인 형상을 평가해야 한다.

유용한 기하학적 표현(Geometric Representation)은 연속적인 표면 변화와 이산적인 불연속성을 구분해야 한다. 완만한 기복은 일반적으로 매끄러운 고도 함수(Smooth Elevation Function)로 표현할 수 있지만, 수직 단차(Vertical Step), 열린 틈(Open Gap), 날카로운 모서리(Sharp Edge)는 명시적인 경계 표현(Explicit Boundary Description)이 필요할 수 있다. 특히 높이 지도(Height Map)는 돌출 구조물 아래와 같이 동일한 수평 위치에 여러 표면 고도가 존재하는 경우 한계가 있다. 이러한 환경에서는 점군(Point Cloud), 메시(Mesh), 체적 표현(Volumetric Representation)이 필요할 수 있다.

지형 형상은 의도된 주행 경로(Intended Travel Path)와의 관계에서도 해석해야 한다. 동일한 물리적 표면이라도 접근 방향(Approach Direction)과 바퀴의 횡방향 위치(Lateral Wheel Position)에 따라 서로 다른 기하학적 문제를 발생시킬 수 있다. 대각선 능선(Diagonal Ridge)은 바퀴에 순차적인 가진(Sequential Wheel Excitation)을 발생시키는 반면, 주행 방향에 수직인 능선(Perpendicular Ridge)은 좌우 바퀴에 거의 동시에 영향을 줄 수 있다. 따라서 경로 의존적 프로파일 추출(Path-Dependent Profile Extraction)은 실제 지형 조건을 평가하는 데 필수적이다.

지형 형상 데이터(Terrain Geometry Data)의 품질은 후속 이동 성능 계산에 직접적인 영향을 미친다. 고도 오차(Elevation Error)는 경사, 곡률, 지상고, 예측 바퀴 변위(Predicted Wheel Displacement)에 전파될 수 있으며, 특히 수치 미분(Numerical Differentiation)을 적용할 때 영향이 커질 수 있다. 공학 데이터셋(Engineering Dataset)은 측정 단위(Measurement Unit), 좌표 정의(Coordinate Definition), 공간 해상도(Spatial Resolution), 처리 이력(Processing History), 불확실성 정보(Uncertainty Information)를 보존해야 한다. 이러한 기록은 지형 모델의 재현성과 특정 차량 구성에 대한 적합성 평가를 지원한다.

지형 높이 프로파일(Terrain Height Profile)과 표면 형상(Surface Geometry)은 도로 거칠기(Road Roughness), 개별 장애물(Discrete Obstacle), 경사(Slope), 표면 특성(Surface Property), 지형 재구성(Terrain Reconstruction)에 대한 후속 연구의 기하학적 기반을 형성한다. 이들의 핵심적인 공학적 가치는 실제 지면 조건을 바퀴 치수와 차량 구조에 연계할 수 있는 측정 가능한 공간 정보로 변환하는 데 있다. 지형 형상이 적절하게 특성화되면 일관된 이동 성능 평가, 기계 설계 의사결정(Mechanical Design Decision), 시뮬레이션(Simulation), 현장 검증(Field Validation)을 지원할 수 있다.

## 02.02 Road Roughness and ISO 8608 Reference

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

도로 거칠기(Road Roughness)는 이상적인 기준 프로파일(Reference Profile)에 대한 주행 표면(Traveling Surface)의 불규칙한 수직 높이 변화를 설명한다. 이러한 변화는 바퀴 가진(Wheel Excitation), 서스펜션 변위(Suspension Displacement), 차체 진동(Chassis Vibration), 견인력 일관성(Traction Consistency), 구조 하중(Structural Loading)에 영향을 미친다. 산업용 바닥(Industrial Floor), 포장도로(Paved Road), 실외 통로(Outdoor Pathway)에서 운행하는 자율이동로봇(Autonomous Mobile Robot, AMR)에서 거칠기는 이동 중 발생하는 기계적 교란(Mechanical Disturbance)을 나타내는 중요한 기하학적 지표(Geometric Indicator)이다.

도로 거칠기는 다양한 공간 파장(Spatial Wavelength)에 걸쳐 분포하는 표면 불규칙성(Surface Irregularity)을 나타낸다는 점에서 개별 장애물(Isolated Obstacle)과 구별된다. 단일 단차(Step)나 포트홀(Pothole)은 개별적인 기하학적 특성(Discrete Geometric Feature)으로 평가할 수 있지만, 거칠기는 주행 경로를 따라 반복적으로 발생하는 높이 변화를 특성화한다. 이러한 변화는 포장 시공(Pavement Construction), 표면 마모(Surface Wear), 재료 변형(Material Deformation), 이음부(Joint), 노출된 골재(Embedded Aggregate), 환경적 열화(Environmental Deterioration) 등에서 발생할 수 있다.

국제표준화기구(International Organization for Standardization, ISO)는 측정된 고도 데이터(Elevation Data)와 공간 주파수 특성(Spatial Frequency Characteristics)을 통해 도로 표면 프로파일(Road Surface Profile)을 설명하기 위한 기준 체계로 ISO 8608을 제정하였다. 이 표준은 도로 프로파일 측정 결과를 보고하고 파워 스펙트럼 밀도(Power Spectral Density, PSD)를 평가하는 방법을 제공한다. 주요 가치는 표면 거칠기를 비교하고 차량 동역학 분석(Vehicle Dynamic Analysis)에 필요한 대표적인 도로 입력을 생성할 수 있는 일관된 기준을 확립하는 데 있다.

도로 고도 프로파일(Road Elevation Profile)은 z(x)로 표현할 수 있으며, 여기서 x는 종방향 거리(Longitudinal Distance)를, z는 선택된 기준에 대한 수직 변위(Vertical Displacement)를 나타낸다. 측정된 프로파일에는 장파장 기복(Long-Wavelength Undulation), 중간 규모의 불규칙성(Medium-Scale Irregularity), 단파장 표면 질감(Short-Wavelength Surface Texture)이 함께 포함된다. 이러한 성분을 분리하면 차량 차체 운동(Vehicle Body Motion), 서스펜션 거동(Suspension Behavior), 바퀴 접촉 동역학(Wheel Contact Dynamics)에 영향을 미칠 가능성이 높은 기하학적 특성을 식별할 수 있다.

공간 주파수(Spatial Frequency)는 단위 거리당 고도 변화가 얼마나 자주 발생하는지를 나타내며, 일반적으로 미터당 사이클(Cycles per Meter)로 표현한다. 공간 주파수는 공간 파장(Spatial Wavelength)의 역수이므로 높은 공간 주파수는 짧은 표면 형상에 해당한다. 로봇이 일정한 속도 v로 이동할 때 공간 주파수 n은 f = vn의 시간 가진 주파수(Temporal Excitation Frequency)를 발생시킨다. 따라서 동일한 지형 거칠기라도 주행 속도에 따라 서로 다른 동적 응답(Dynamic Response)을 생성할 수 있다.

파워 스펙트럼 밀도(Power Spectral Density, PSD)는 고도 분산(Elevation Variance)이 공간 주파수에 따라 어떻게 분포하는지를 통계적으로 나타낸다. PSD는 개별 표면 형상을 모두 설명하는 대신 측정 프로파일의 전체 스펙트럼 성분(Spectral Content)을 특성화한다. 이러한 표현은 서로 다른 도로 구간을 비교하고, 확률적 지형 모델(Stochastic Terrain Model)을 개발하며, 이동로봇 플랫폼이 경험하는 진동 가진(Vibration Excitation)을 예측하는 데 특히 유용하다.

ISO 8608 기반 분석(ISO 8608-Based Analysis)에서 변위 파워 스펙트럼 밀도(Displacement PSD)는 일반적으로 Gd(n) = Gd(n0)(n/n0)\^(-w)의 멱법칙 관계(Power-Law Relationship)를 이용하여 근사한다. 여기서 Gd(n)은 공간 주파수 n에서의 변위 PSD를, n0는 기준 공간 주파수(Reference Spatial Frequency)를, w는 스펙트럼 지수(Spectral Exponent)를 의미한다. 이 관계는 공간 주파수에 따라 표면 고도 에너지(Surface Elevation Energy)가 어떻게 변화하는지를 단순화하여 설명한다.

일반적으로 사용되는 기준 공간 주파수(Reference Spatial Frequency)는 n0 = 0.1 cycles/m이며, 이는 10m의 공간 파장(Spatial Wavelength)에 해당한다. 이 기준 주파수에서의 PSD 크기(PSD Magnitude)는 비교 분석을 위한 편리한 거칠기 지표(Roughness Descriptor)를 제공한다. 대표적인 도로 모델에서는 약 2의 스펙트럼 지수(Spectral Exponent)를 자주 사용하지만, 실제 측정된 표면은 시공 상태, 열화 정도, 환경 조건에 따라 서로 다른 스펙트럼 기울기(Spectral Slope)를 나타낼 수 있다.

ISO 8608 거칠기 등급(Roughness Classification)은 일반적으로 기준 PSD 수준이 증가하는 문자 기반 등급(Lettered Class)으로 설명된다. 이러한 등급은 대표적인 도로 프로파일을 비교하는 실용적인 방법을 제공하지만, 해석할 때는 적용되는 표준 판본(Standard Edition)과 등급 경계(Classification Boundary)를 고려해야 한다. 서로 다른 프로파일이 유사한 PSD 크기를 가지면서도 국부적인 형상은 다를 수 있으므로, 거칠기 등급만으로 표면의 모든 특성을 설명할 수는 없다.

도로 거칠기 측정(Road Roughness Measurement)에는 정의된 경로를 따라 수집한 충분히 정확한 고도 데이터(Elevation Data)가 필요하다. 요구되는 공간 해상도(Spatial Resolution)에 따라 프로파일 측정기(Profilometer), 레이저 변위 센서(Laser Displacement Sensor), 3차원 스캐너(Three-Dimensional Scanner), 측량 시스템(Surveying System)을 사용할 수 있다. 측정 과정에서는 인위적인 불규칙성이 지형 프로파일에 포함되지 않도록 샘플링 간격(Sampling Interval), 센서 보정(Sensor Calibration), 차량 운동 영향(Vehicle Motion Effect), 좌표 정렬(Coordinate Alignment)을 관리해야 한다.

샘플링 거리(Sampling Distance)는 에일리어싱(Aliasing) 없이 분석할 수 있는 최대 공간 주파수를 결정하므로 특히 중요하다. 샘플링 원리(Sampling Principle)에 따르면 이론적으로 표현 가능한 최대 공간 주파수는 공간 샘플링 주파수(Spatial Sampling Rate)의 절반이다. 실제 측정에는 추가적인 필터링(Filtering)과 충분한 센서 대역폭(Sensor Bandwidth)이 필요하다. 샘플링이 불충분하면 단파장 불규칙성이 누락되거나 더 긴 표면 변화로 잘못 표현될 수 있다.

측정된 고도 프로파일에는 전체 도로 경사(Overall Road Inclination)나 점진적인 고도 변화와 관련된 저주파 추세(Low-Frequency Trend)가 포함되는 경우가 많다. 스펙트럼 특성(Spectral Property)을 계산할 때 이러한 추세를 거칠기 성분(Roughness Component)과 분리해야 할 수 있다. 추세 제거(Detrending)와 필터링(Filtering)은 통계적 일관성(Statistical Consistency)을 향상시킬 수 있지만, 선택한 처리 방법을 문서화해야 한다. 과도한 필터링은 차량 가진에 크게 기여하는 실제 지형 특성을 제거할 수 있다.

PSD 추정(PSD Estimation)은 일반적으로 측정된 프로파일을 적절한 구간으로 분할하고 스펙트럼 분석 기법(Spectral Analysis Technique)을 적용하여 수행한다. 윈도잉(Windowing), 평균화(Averaging), 주파수 해상도(Frequency Resolution)는 추정된 스펙트럼의 안정성에 영향을 미친다. 측정 구간이 짧으면 장파장 지형 변화에 대한 정보가 부족할 수 있으며, 지나치게 긴 구간은 서로 다른 통계적 특성을 가진 표면을 결합할 수 있다. 따라서 측정 길이(Measurement Length)는 의도된 거칠기 평가 목적에 적합해야 한다.

도로 거칠기는 자율이동로봇(Autonomous Mobile Robot)에 일반 승용차(Conventional Passenger Vehicle)와 다른 영향을 미친다. 로봇 플랫폼은 일반적으로 더 작은 바퀴(Smaller Wheel), 짧은 축간거리(Shorter Wheelbase), 서로 다른 서스펜션 특성(Suspension Characteristics)을 가지기 때문이다. 대형 차량에서는 사소하게 여겨지는 표면 형상이 소형 로봇에서는 상당한 바퀴 변위(Wheel Displacement)를 발생시킬 수 있다. 따라서 거칠기 평가는 일반 도로 차량을 대상으로 개발된 등급에만 의존하지 않고 차량 규모(Vehicle Scale)를 고려해야 한다.

바퀴 직경(Wheel Diameter)은 측정된 지형 거칠기가 바퀴 중심 운동(Wheel-Center Motion)으로 전달되는 방식에 영향을 미친다. 강체 바퀴(Rigid Wheel)는 일부 단파장 표면 변화를 기하학적으로 필터링하며, 타이어 유연성(Tire Compliance)은 추가적인 변형(Deformation)과 감쇠(Damping)를 발생시킨다. 따라서 서스펜션이 실제로 경험하는 유효 가진(Effective Excitation)은 원래 지형 고도 프로파일과 다를 수 있다. 정확한 동역학 분석에는 바퀴 형상, 타이어 특성, 접촉 역학(Contact Mechanics), 운행 속도를 함께 고려해야 한다.

도로 거칠기와 차량 진동(Vehicle Vibration)의 관계는 서스펜션 강성(Suspension Stiffness), 감쇠(Damping), 질량 분포(Mass Distribution), 구조 공진(Structural Resonance)의 영향을 크게 받는다. 차량 고유진동수(Natural Frequency)에 가까운 지형 가진은 변위 또는 가속도를 증폭시킬 수 있다. 카메라(Camera), 라이다(LiDAR), 매니퓰레이터(Manipulator), 정밀 적재물(Precision Payload)을 탑재한 로봇에서는 지형을 기하학적으로 통과할 수 있더라도 이러한 진동이 센싱 성능(Sensing Performance)과 기계적 안정성(Mechanical Stability)을 저하시킬 수 있다.

거칠기는 바퀴-지면 접촉 연속성(Wheel-Ground Contact Continuity)과 수직하중 변화(Normal Load Variation)에도 영향을 미친다. 급격한 표면 고도 변화는 특히 강체형 플랫폼(Rigid Platform)이나 서스펜션 변위가 작은 플랫폼에서 개별 바퀴의 일시적인 하중 감소(Wheel Unloading)를 발생시킬 수 있다. 수직하중이 감소하면 가용 견인력(Available Traction)이 줄어들고 운동 제어(Motion Control)가 불안정해질 수 있다. 다륜 로봇에서는 서스펜션 관절 운동(Suspension Articulation)과 바퀴 간격(Wheel Spacing)이 이러한 교란이 차체와 구동계(Drivetrain)에 분산되는 방식을 결정한다.

단일 종방향 거칠기 프로파일(Longitudinal Roughness Profile)만으로는 여러 바퀴 경로(Wheel Track)를 가진 차량이 경험하는 지형을 완전히 설명할 수 없다. 좌우 바퀴 경로는 서로 다른 고도 스펙트럼(Elevation Spectrum)과 공간 상관관계(Spatial Correlation)를 가질 수 있다. 이러한 차이는 피치(Pitch)와 수직 운동(Vertical Motion)뿐 아니라 롤 가진(Roll Excitation)도 발생시킨다. 4륜, 6륜, 관절형 플랫폼(Articulated Platform)에서는 다중 경로 지형 측정(Multi-Track Terrain Measurement)이 차체 응답과 하중 재분배를 평가하는 데 더 완전한 기반을 제공한다.

통계적 거칠기 모델(Statistical Roughness Model)은 시뮬레이션(Simulation)과 설계 평가(Design Evaluation)를 위한 합성 지형 프로파일(Synthetic Terrain Profile)을 생성하는 데 사용할 수 있다. 목표 PSD(Target PSD)는 적절한 스펙트럼 합성 기법(Spectral Synthesis Method)을 통해 공간 고도 신호(Spatial Elevation Signal)로 변환할 수 있다. 무작위 위상 정보(Random Phase Information)를 사용하면 유사한 통계적 특성을 가진 여러 실현 프로파일(Realization Profile)을 생성할 수 있다. 이러한 합성 프로파일은 바퀴 구성, 서스펜션 설계, 차량 속도, 제어 전략(Control Strategy)의 반복 가능한 비교를 지원한다.

그러나 PSD 기반 지형 생성(PSD-Based Terrain Generation)에는 중요한 한계가 있다. 통계적 유사성(Statistical Similarity)이 동일한 국부 형상(Local Geometry), 장애물 분포(Obstacle Distribution), 극단적인 고도 변화(Extreme Elevation Event)를 보장하지는 않는다. 합성 프로파일은 평균적인 스펙트럼 특성을 재현하면서도 개별 단차, 날카로운 모서리, 깊은 포트홀, 불연속성을 표현하지 못할 수 있다. 이러한 특성은 장애물 지상고(Obstacle Clearance), 충격 하중(Impact Loading), 최대 통과 능력(Maximum Traversal Capability)을 평가할 때 별도로 모델링해야 한다.

도로 거칠기 측정 결과는 수직 가속도(Vertical Acceleration), 서스펜션 스트로크(Suspension Travel), 바퀴 하중 변화(Wheel Load Variation), 진동 노출(Vibration Exposure), 에너지 소비(Energy Consumption)와 같은 차량별 성능 지표(Vehicle-Specific Performance Metric)와 통합해야 한다. 이러한 관계를 통해 지형 등급(Terrain Classification)을 실제 로봇 운용 능력(Robotic Operating Capability)의 관점에서 해석할 수 있다. 결과적인 분석은 속도 선택(Speed Selection), 서스펜션 용량 선정(Suspension Sizing), 구조 내구성 평가(Structural Durability Evaluation), 지형 의존적 임무 계획(Terrain-Dependent Mission Planning)을 지원한다.

공학적 검증(Engineering Validation)을 위해 측정된 거칠기 프로파일은 센서 사양(Sensor Specification), 샘플링 해상도(Sampling Resolution), 측정 길이(Measurement Length), 처리 방법(Processing Method), 환경 조건(Environmental Condition)과 함께 보존해야 한다. PSD 추정값과 거칠기 등급은 원본 고도 데이터(Original Elevation Data)까지 추적할 수 있어야 한다. 이러한 접근 방식은 실험실 시험(Laboratory Testing), 수치 시뮬레이션(Numerical Simulation), 현장 측정(Field Measurement) 사이의 일관된 비교를 가능하게 하며, 데이터 처리 방식의 불일치로 발생하는 불확실성을 줄인다.

ISO 8608은 분포형 도로 거칠기(Distributed Road Roughness)를 설명하는 유용한 기준을 제공하지만, 특정 자율이동로봇이 해당 지형을 통과할 수 있는지를 독립적으로 결정하지는 않는다. 지형 통과 가능성(Traversability)은 장애물 형상(Obstacle Geometry), 표면 마찰(Surface Friction), 토양 강도(Soil Strength), 바퀴 치수(Wheel Dimensions), 서스펜션 특성(Suspension Characteristics), 차량 안정성(Vehicle Stability)에 의해서도 결정된다. 따라서 거칠기 분석(Roughness Analysis)은 독립적인 이동 성능 기준으로 사용하기보다 광범위한 지형 형상(Terrain Geometry) 및 바퀴-지면 역학(Wheel-Ground Mechanics)과 통합하여 평가해야 한다.

## 02.03 Steps Curbs Gaps Trenches and Potholes

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

단차(Step), 연석(Curb), 틈(Gap), 도랑(Trench), 포트홀(Pothole)은 자율이동로봇(Autonomous Mobile Robot, AMR)에 특정한 기하학적 제약조건(Geometric Constraint)을 부과하는 개별적인 지형 불연속 요소(Terrain Discontinuity)이다. 분포형 도로 거칠기(Distributed Road Roughness)와 달리 이러한 지형 특성은 고도(Elevation)나 지면 지지(Ground Support)에 국부적인 변화를 발생시켜 정상적인 바퀴 운동(Wheel Motion)을 방해할 수 있다. 장애물의 치수(Dimension), 모서리 형상(Edge Shape), 방향(Orientation), 공간적 배치(Spatial Arrangement)는 바퀴가 장애물과 접촉하는 방식과 차량이 충분한 지상고(Ground Clearance) 및 연속적인 지지 상태를 유지할 수 있는지를 결정한다.

단차(Step)는 대체로 수평인 두 표면 사이에서 발생하는 급격한 고도 전이(Elevation Transition)이다. 상승 단차(Ascending Step)는 바퀴가 낮은 표면에서 높은 표면으로 이동해야 하는 조건이며, 하강 단차(Descending Step)는 지지 지면의 고도가 갑자기 낮아지는 조건이다. 단차 형상(Step Geometry)은 일반적으로 수직 높이(Vertical Height), 모서리 날카로움(Edge Sharpness), 표면 방향(Surface Orientation), 접근 방향(Approach Direction)으로 설명된다. 이러한 매개변수는 후속 바퀴 등반(Wheel Climbing) 및 하강 분석(Descent Analysis)에 필요한 기하학적 조건을 설정한다.

연석(Curb)은 도로(Road), 보도(Sidewalk), 산업용 통로(Industrial Pathway), 하역 구역(Loading Area)에서 흔히 발견되는 돌출 경계 구조물(Raised Boundary)이다. 연석은 단차와 유사할 수 있지만, 둥근 모서리(Rounded Edge), 경사진 전면(Inclined Face), 배수로(Drainage Channel), 불규칙한 전이 구간(Irregular Transition)을 포함할 수 있다. 따라서 연석 높이(Curb Height)만으로는 장애물을 충분히 설명할 수 없다. 정확한 특성화에는 연석 단면(Curb Cross-Section), 모서리 반지름(Edge Radius), 전면 경사각(Face Inclination), 주변 지면 형상(Surrounding Ground Geometry)이 포함되어야 한다.

차량 주행 방향(Travel Direction)과 장애물 모서리(Obstacle Edge) 사이의 접근각(Approach Angle)은 바퀴 접촉(Wheel Engagement)에 큰 영향을 미친다. 수직 접근(Perpendicular Approach)에서는 동일 차축(Axle)의 바퀴들이 거의 동시에 단차에 접촉할 수 있지만, 비스듬한 접근(Oblique Approach)에서는 순차적인 접촉(Sequential Contact)이 발생한다. 순차적인 접촉은 비대칭 바퀴 고도(Asymmetric Wheel Elevation)와 차량 롤(Vehicle Roll)을 발생시킬 수 있다. 따라서 지형 측정(Terrain Measurement)에서는 모든 단차나 연석을 1차원 높이 변화(One-Dimensional Height Change)로 표현하지 않고 장애물 방향을 보존해야 한다.

틈(Gap)은 측정 가능한 수평 거리(Horizontal Distance)에 걸쳐 지면 접촉(Ground Contact)이 존재하지 않는 지지 표면(Supporting Surface)의 단절 구간이다. 틈의 형상(Gap Geometry)은 주로 개구부 폭(Opening Width), 깊이(Depth), 모서리 구성(Edge Configuration), 주행 방향에 대한 방향(Orientation)으로 설명된다. 핵심적인 문제는 개구부 깊이 자체가 아니라, 바퀴와 차량 구성(Wheel and Vehicle Configuration)이 지지되지 않는 구간(Unsupported Region)을 통과하는 동안 충분한 지지 상태를 유지할 수 있는지에 있다.

도랑(Trench)은 차량의 예정 주행 경로(Intended Path)를 가로지르거나 따라 연장될 수 있는 길쭉한 함몰부(Elongated Depression) 또는 굴착부(Excavation)이다. 도랑 형상(Trench Geometry)에는 폭(Width), 깊이(Depth), 측벽 경사(Sidewall Inclination), 바닥 형상(Bottom Shape), 모서리 안정성(Edge Stability)이 포함된다. 좁은 도랑은 틈과 유사할 수 있지만, 넓은 도랑에서는 바퀴가 함몰부로 내려갔다가 다시 올라와야 할 수 있다. 이러한 조건은 서로 다른 기하학적 상호작용(Geometric Interaction)을 발생시키므로 지형 분류(Terrain Classification) 과정에서 구분해야 한다.

포트홀(Pothole)은 일반적으로 포장 열화(Pavement Deterioration), 침식(Erosion), 재료 이동(Material Displacement)에 의해 발생하는 국부적인 표면 함몰부(Localized Surface Depression)이다. 포트홀의 경계(Boundary)는 불규칙할 수 있으며, 개구부 내부에서 깊이가 크게 달라질 수 있다. 따라서 포트홀은 단일 깊이 값보다 3차원 함몰 표면(Three-Dimensional Depression Surface)으로 표현하는 것이 적절하다. 기하학적 심각도(Geometric Severity)는 개구부 치수, 바닥 고도(Bottom Elevation), 모서리 경사(Edge Slope), 바퀴 경로 정렬(Wheel-Path Alignment)에 따라 달라진다.

장애물 높이(Obstacle Height)는 단차와 연석에서 가장 중요한 기하학적 측정값(Geometric Measurement) 중 하나이다. 이는 관련된 하부 지지 표면(Lower Supporting Surface)과 상부 지지 표면(Upper Supporting Surface) 사이의 수직 높이 차이로 정의된다. 그러나 측정 과정에서는 국부 지면 경사(Local Ground Inclination)와 불균일한 기준 표면(Uneven Reference Surface)을 고려해야 한다. 특정 위치에서 측정한 공칭 단차 높이(Nominal Step Height)는 다른 방향에서 접근하는 바퀴가 실제로 경험하는 고도 차이를 나타내지 않을 수 있다.

장애물 폭(Obstacle Width)과 종방향 길이(Longitudinal Extent)는 틈, 도랑, 포트홀에서도 중요하다. 좁은 함몰부(Narrow Depression)는 바퀴 중심 변위(Wheel-Center Displacement)가 크게 발생하지 않은 상태로 통과할 수 있지만, 넓은 함몰부에서는 바퀴가 반대쪽 모서리에 도달하기 전에 깊이 내려갈 수 있다. 장애물 치수와 바퀴 직경(Wheel Diameter)의 관계는 잠재적인 접촉 형상(Contact Geometry)을 결정하지만, 완전한 통과 능력(Traversal Capability)은 차량 하중(Vehicle Loading)과 기계적 제약조건(Mechanical Constraint)에도 영향을 받는다.

모서리 형상(Edge Geometry)은 바퀴가 지형 불연속 구간(Terrain Discontinuity)에 접근할 때 접촉이 형성되는 방식에 영향을 미친다. 날카로운 수직 모서리(Sharp Vertical Edge)는 동일한 공칭 높이를 가진 둥근 모서리(Rounded Edge)나 모따기 모서리(Chamfered Edge)와 다른 접촉 전이(Contact Transition)를 발생시킨다. 따라서 정확한 기하학적 모델링(Geometric Modeling)이 필요한 경우 모서리 반지름(Edge Radius), 국부 곡률(Local Curvature), 표면 경사(Surface Inclination)를 기록해야 한다. 모든 장애물 모서리를 완전히 날카로운 형상으로 단순화하면 예측 바퀴 중심 궤적(Predicted Wheel-Center Trajectory)에 오차가 발생할 수 있다.

강체 바퀴(Rigid Wheel)와 단차 사이의 기하학적 상호작용(Geometric Interaction)은 바퀴 반지름(Wheel Radius)과 장애물 모서리 위치(Obstacle Corner Location)를 이용하여 분석할 수 있다. 바퀴가 상승 단차(Ascending Step)에 접근하면 잠재적인 접촉점(Potential Contact Point)이 하부 지면에서 단차 모서리 방향으로 이동한다. 결과적인 바퀴 중심 궤적(Wheel-Center Trajectory)은 장애물 높이와 바퀴 반지름에 따라 달라진다. 이러한 기하학적 관계는 후속 등반력(Climbing Force)과 요구 구동 토크(Required Drive Torque) 계산의 기초를 제공한다.

하강 장애물(Descending Obstacle)은 지지 표면(Supporting Surface)이 위쪽이 아니라 아래쪽으로 이동하기 때문에 서로 다른 기하학적 문제를 발생시킨다. 낙차(Drop)에 접근하는 바퀴는 하부 표면을 향해 내려가기 전에 상부 모서리에 의해 일시적으로 지지될 수 있다. 결과적인 수직 변위(Vertical Displacement)는 바퀴 형상, 장애물 깊이, 차량 제약조건(Vehicle Constraint)에 따라 달라진다. 깊이가 커지면 바퀴가 지지력을 상실하거나 상당한 하강 운동(Downward Motion)을 경험할 수 있으므로 동적 평가(Dynamic Evaluation)가 필요하다.

틈 통과 형상(Gap-Crossing Geometry)을 평가하려면 분리된 두 지지 모서리(Supporting Edge)와 바퀴 사이의 상호작용을 분석해야 한다. 바퀴는 충분히 좁은 개구부를 가로질러 지지될 수 있지만, 허용 가능한 폭(Allowable Width)은 바퀴 반지름, 모서리 고도(Edge Elevation), 접촉 조건(Contact Condition)에 따라 달라진다. 개구부가 더 넓으면 바퀴 중심이 반대쪽 모서리에 도달하기 전에 틈 내부로 내려갈 수 있다. 이러한 전이 과정에서는 다른 바퀴들이 지지력을 제공할 수 있으므로 전체 차량 구성(Complete Vehicle Configuration)을 고려해야 한다.

차량에 대한 도랑의 방향(Trench Orientation)은 실제 통과 조건(Crossing Condition)을 크게 변화시킬 수 있다. 주행 방향에 수직인 도랑(Perpendicular Trench)은 동일 차축의 양쪽 바퀴에 거의 동시에 영향을 미칠 수 있다. 대각선 도랑(Diagonal Trench)은 불균일한 지지 상태(Unequal Support)와 상당한 롤 변위(Roll Displacement)를 발생시킬 수 있다. 종방향 도랑(Longitudinal Trench)은 반대쪽 바퀴가 지지되는 동안 한쪽 바퀴 경로에 지속적으로 영향을 미쳐 비대칭 차량 자세(Asymmetric Vehicle Posture)와 하중 분포(Load Distribution)를 형성할 수 있다.

포트홀 형상(Pothole Geometry)은 바퀴가 진입하는 위치에 따라 동일한 함몰부에서도 서로 다른 응답이 발생하므로 바퀴 경로 위치(Wheel-Path Position)에 특히 민감하다. 중앙을 통과하는 바퀴는 최대 깊이(Maximum Depth)를 경험할 수 있지만, 경계 부근을 통과하는 바퀴는 얕은 고도 변화만 경험할 수 있다. 따라서 포트홀 특성화(Pothole Characterization)에는 최대 깊이에만 의존하지 않고 공간적 범위(Spatial Extent)와 깊이 분포(Depth Distribution)를 포함해야 한다.

지형 불연속 요소(Terrain Discontinuity)는 차량 축간거리(Wheelbase), 윤거(Track Width), 지상고(Ground Clearance)와의 관계에서도 평가해야 한다. 로봇의 개별 바퀴가 장애물을 통과할 수 있더라도 차체 형상(Chassis Geometry)으로 인해 전체 차량의 통과가 제한될 수 있다. 예를 들어 볼록한 전이 구간(Convex Transition)은 차체 하부 간섭(Underside Interference)을 발생시킬 수 있으며, 깊은 도랑은 바퀴 하강 중 지상고를 감소시킬 수 있다. 따라서 기하학적 적합성(Geometric Compatibility)을 평가하려면 전체 차량 외형 영역(Vehicle Envelope)을 분석해야 한다.

다륜 플랫폼(Multiwheel Platform)은 서로 다른 위치의 바퀴들이 지형 불연속 요소를 순차적으로 경험하므로 추가적인 기하학적 관계를 형성한다. 4륜 및 6륜 차량은 일부 바퀴가 장애물을 통과하는 동안 안정적인 지면에 남아 있는 다른 바퀴를 통해 지지력을 유지할 수 있다. 이러한 구성의 효과는 바퀴 간격(Wheel Spacing), 서스펜션 관절 운동(Suspension Articulation), 차체 강성(Chassis Rigidity), 장애물 방향(Obstacle Orientation)에 따라 달라진다. 지형 측정은 이러한 상호작용을 평가할 수 있을 만큼 충분한 공간적 세부 정보를 보존해야 한다.

정확한 장애물 측정(Obstacle Measurement)은 레이저 스캐닝(Laser Scanning), 깊이 영상(Depth Imaging), 구조광 센싱(Structured-Light Sensing), 직접 측량(Direct Surveying)을 통해 수행할 수 있다. 3차원 점군(Three-Dimensional Point Cloud)과 표면 메시(Surface Mesh)는 불규칙한 포트홀, 손상된 연석, 복잡한 도랑 경계를 표현하는 데 특히 유용하다. 측정 해상도(Measurement Resolution)는 날카로운 모서리와 좁은 개구부를 보존할 수 있을 만큼 충분해야 한다. 수직면이나 깊은 함몰부 주변의 누락된 관측값(Missing Observation)은 자동으로 평탄한 지면으로 해석하지 않고 명시적으로 식별해야 한다.

높이 지도(Height Map)는 다양한 지형 장애물을 효율적으로 표현하는 방법이지만, 수직 벽(Vertical Wall)과 지지되지 않는 영역(Unsupported Region) 주변에서는 한계가 있다. 높이 지도는 단차를 급격한 고도 변화로 표현할 수 있지만, 돌출 구조물(Overhang)이나 동일한 수평 좌표에 여러 표면이 존재하는 상황을 완전히 설명할 수 없다. 틈과 도랑에도 관측되지 않은 영역(Unobserved Region)이 포함될 수 있다. 지지 경계(Support Boundary)가 중요한 경우에는 보다 완전한 기하학적 표현(Geometric Representation)이 필요할 수 있다.

장애물 형상(Obstacle Geometry)은 지형 유형 간 비교를 지원할 수 있도록 일관된 매개변수(Consistent Parameter)를 사용하여 기록해야 한다. 관련 지표(Descriptor)에는 최대 높이 또는 깊이(Maximum Height or Depth), 개구부 폭(Opening Width), 모서리 반지름(Edge Radius), 국부 경사(Local Slope), 방향(Orientation), 공간 점유 영역(Spatial Footprint)이 포함된다. 이러한 측정값에는 좌표 기준(Coordinate Reference)과 불확실성 추정값(Uncertainty Estimate)이 연결되어야 한다. 표준화된 기하학적 설명(Standardized Geometric Description)을 사용하면 동일한 지형 특성을 서로 다른 바퀴 크기와 차량 구조에 대해 평가할 수 있다.

측정 불확실성(Measurement Uncertainty)은 장애물 치수가 로봇의 기하학적 한계(Geometric Limit)에 근접할 때 특히 중요해진다. 단차 높이, 도랑 폭, 모서리 위치의 작은 오차도 예측 접촉 순서(Predicted Contact Sequence)를 크게 변화시킬 수 있다. 센서 잡음(Sensor Noise), 가림 현상(Occlusion), 표면 반사율(Surface Reflectivity), 공간 샘플링(Spatial Sampling)은 모두 추정된 형상에 영향을 미칠 수 있다. 따라서 공학적 평가(Engineering Evaluation)에서는 측정된 장애물 치수를 정확한 값으로 취급하기보다 보수적인 안전 여유(Conservative Margin)를 적용해야 한다.

개별 장애물 형상(Discrete Obstacle Geometry)은 후속 바퀴 등반(Wheel Climbing), 틈 가로지르기(Gap Bridging), 포트홀 통과(Pothole Traversal), 다륜 하중 재분배(Multiwheel Load Redistribution) 분석의 기초를 제공한다. 기하학적 측정(Geometric Measurement)은 지형의 물리적 구성을 정의하지만, 그 자체만으로 성공적인 통과 여부를 결정하지는 않는다. 견인력(Traction), 가용 토크(Available Torque), 서스펜션 거동(Suspension Behavior), 구조적 지상고(Structural Clearance), 동적 안정성(Dynamic Stability)도 함께 고려해야 한다. 이러한 요소를 통합하면 지형 적합성(Terrain Compatibility)과 자율이동로봇의 이동 성능 한계(Mobility Limit)를 신뢰성 있게 평가할 수 있다.

## 02.04 Slope Cross Slope and Surface Undulation

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

종방향 경사(Slope), 횡경사(Cross-Slope), 표면 기복(Surface Undulation)은 자율이동로봇(Autonomous Mobile Robot, AMR)의 이동 성능(Mobility), 안정성(Stability), 기계적 하중(Mechanical Loading)에 영향을 미치는 연속적인 지형 형상(Continuous Terrain Geometry)을 설명한다. 개별 장애물(Isolated Obstacle)과 달리 이러한 특성은 측정 가능한 거리에 걸쳐 연장되며, 통과 과정 전반에서 차량 자세(Vehicle Posture)에 영향을 미친다. 이를 평가하려면 고도 구배(Elevation Gradient), 주행 방향(Travel Direction), 공간 파장(Spatial Wavelength), 지형 형상과 차량 치수 사이의 관계를 고려해야 한다.

종방향 경사(Longitudinal Slope)는 의도된 주행 방향을 따라 나타나는 지형의 기울기를 의미한다. 이는 로봇이 오르막(Ascending), 내리막(Descending), 또는 국부적으로 평탄한 표면(Locally Level Surface)을 주행하는지를 결정한다. 경사는 각도(Degree) 또는 백분율 구배(Percentage Grade)로 표현할 수 있으며, 백분율 구배는 수평 거리에 대한 수직 고도 변화의 비율로 계산한다. 백분율 구배와 경사각(Angular Inclination)은 수치적으로 동일하지 않으므로 일관된 정의를 사용하는 것이 중요하다.

지형 고도 프로파일(Terrain Elevation Profile)이 z = h(x)로 표현될 때 국부 종방향 경사각(Local Longitudinal Slope Angle)은 θ = arctan(dh/dx)로 나타낼 수 있다. 정의된 좌표 규약(Coordinate Convention)에 따라 양수와 음수는 각각 상승 구배(Ascending Gradient)와 하강 구배(Descending Gradient)를 의미한다. 실제 측정에서는 이산 고도 샘플(Discrete Elevation Sample)을 이용하여 미분값을 추정한다. 결과적인 경사는 샘플링 해상도(Sampling Resolution), 필터링(Filtering), 고도 차이를 계산하는 거리 구간(Distance Interval)에 따라 달라진다.

평균 경사(Average Slope)와 국부 경사(Local Slope)는 서로 다른 공학적 정보를 제공한다. 평균 경사는 선택된 지형 구간 전체의 고도 변화를 설명하지만, 국부 경사는 더 큰 기울기를 가진 짧은 구간을 식별한다. 평균 구배가 완만한 경로라도 로봇의 기하학적 한계(Geometric Limit)나 견인력 한계(Traction Limit)를 초과하는 급경사 전이 구간(Steep Transition)을 포함할 수 있다. 따라서 지형 평가(Terrain Assessment)에서는 구간별 구배(Segment-Level Gradient)와 국부 최대 경사(Localized Maximum Slope)를 모두 보존해야 한다.

횡경사(Cross-Slope)는 차량 주행 방향에 수직인 방향으로 나타나는 지형의 기울기를 의미한다. 횡경사는 좌우 바퀴 경로(Wheel Path) 사이에 지면 고도 차이를 발생시켜 차량 롤(Vehicle Roll)과 횡방향 하중 분포(Lateral Load Distribution)에 영향을 미친다. 특히 적재물 높이(Elevated Payload)가 높거나 윤거(Track Width)가 좁거나 서스펜션 관절 운동(Suspension Articulation)이 제한된 로봇에서 중요하다. 횡경사의 영향은 차량의 실제 진행 방향(Heading)을 기준으로 평가해야 한다.

국부적으로 평면인 지형 표면(Locally Planar Terrain Surface)이 z = h(x,y)로 표현될 때 종방향 구배(Longitudinal Gradient)와 횡방향 구배(Lateral Gradient)는 고도의 편미분(Partial Derivative)으로 계산할 수 있다. 구배 벡터(Gradient Vector)는 최대 상승 방향(Direction of Steepest Ascent)을 나타내며, 차량 진행 방향은 이 구배가 종방향 경사와 횡경사로 분해되는 방식을 결정한다. 따라서 동일한 경사면(Inclined Surface)에서도 로봇이 방향을 변경하면 서로 다른 피치(Pitch)와 롤(Roll)의 조합이 발생할 수 있다.

경사 측정(Slope Measurement)에는 명확하게 정의된 좌표계(Coordinate Frame)와 기준 평면(Reference Plane)이 필요하다. 전역 좌표계(Global Coordinates)에서 표현된 지형 구배는 피치 및 롤 가진(Pitch and Roll Excitation)을 평가하기 전에 차량 정렬 좌표계(Vehicle-Aligned Frame)로 변환해야 한다. 센서 장착 방향(Sensor Mounting Orientation), 위치 추정 오차(Localization Error), 차량 자세(Vehicle Attitude)는 이러한 변환에 영향을 미칠 수 있다. 일관된 좌표 정의가 없으면 서로 다른 경로나 센싱 시스템에서 수집한 측정값을 비교할 때 잘못된 결과가 발생할 수 있다.

표면 기복(Surface Undulation)은 파형(Wave), 능선(Ridge), 함몰부(Depression), 완만하게 굴곡진 지형(Rolling Terrain)을 형성하는 반복적이거나 점진적인 고도 변화를 설명한다. 개별 단차(Isolated Step)와 달리 기복은 일반적으로 서로 다른 국부 경사 사이의 연속적인 전이(Continuous Transition)를 포함한다. 기하학적 특성(Geometric Characteristic)에는 진폭(Amplitude), 파장(Wavelength), 곡률(Curvature), 공간 방향(Spatial Orientation)이 포함된다. 이러한 매개변수는 지형이 바퀴 간격, 축간거리, 서스펜션 스트로크(Suspension Travel), 차체 지상고(Chassis Clearance)와 상호작용하는 방식을 결정한다.

기복 진폭(Undulation Amplitude)은 선택된 기준면(Reference Surface)이나 평균 표면(Mean Surface)에 대한 고도 변화의 수직 크기를 나타낸다. 파장(Wavelength)은 반복적인 지형 패턴(Terrain Pattern)이 한 주기를 완료하는 수평 거리를 설명한다. 진폭이 유사한 두 표면이라도 파장이 다르면 서로 다른 차량 응답(Vehicle Response)을 발생시킬 수 있다. 짧은 기복(Short Undulation)은 개별 바퀴를 가진할 수 있으며, 긴 기복(Long Undulation)은 차량 전체의 자세에 영향을 미칠 수 있다.

지형 파장(Terrain Wavelength)과 차량 축간거리(Vehicle Wheelbase)의 관계는 종방향 운동(Longitudinal Motion)에서 특히 중요하다. 파장이 축간거리와 비슷하면 전륜(Front Wheel)과 후륜(Rear Wheel)이 상당히 다른 고도와 경사에 위치할 수 있다. 이러한 조건은 뚜렷한 피치 운동(Pitch Motion)과 서스펜션 변위(Suspension Displacement)를 발생시킬 수 있다. 긴 파장은 일반적으로 차체 방향(Body Orientation)을 더 완만하게 변화시키지만, 그 영향은 여전히 차량 형상(Vehicle Geometry)에 따라 달라진다.

횡경사 변화(Cross-Slope Variation)와 횡방향 기복(Lateral Undulation)은 비대칭 바퀴 지지 조건(Asymmetric Wheel Support Condition)을 발생시킬 수 있다. 대각선 능선(Diagonal Ridge)이나 함몰부는 한쪽 바퀴가 상승하는 동안 다른 바퀴가 하강하도록 만들어 롤 운동(Roll Motion)과 수직하중 분포(Normal Load Distribution)의 변화를 유발할 수 있다. 다륜 플랫폼(Multiwheel Platform)에서 결과적인 차체 자세(Chassis Posture)는 서스펜션 관절 운동과 구조적 유연성(Structural Flexibility)에 따라 달라진다. 단일 종방향 프로파일(Longitudinal Profile)만으로는 이러한 3차원 상호작용(Three-Dimensional Interaction)을 충분히 설명할 수 없다.

지형 곡률(Terrain Curvature)은 거리에 따라 표면 기울기가 얼마나 빠르게 변화하는지를 설명하므로 경사 크기(Slope Magnitude) 이상의 추가 정보를 제공한다. 높은 곡률(High Curvature)은 언덕 정상부(Hill Crest), 골짜기 바닥(Valley Bottom), 서로 다른 경사면 사이의 전이 구간(Transition Region)에서 발생할 수 있다. 이러한 영역은 최대 경사가 완만하더라도 바퀴 중심 궤적(Wheel-Center Trajectory)과 차체 지상고에 영향을 미칠 수 있다. 따라서 복잡한 지형 형상(Complex Terrain Geometry)을 평가할 때 곡률을 포함해야 한다.

볼록 지형 전이(Convex Terrain Transition)는 차량이 능선(Crest)을 통과할 때 잠재적인 지상고 문제(Clearance Problem)를 발생시킨다. 전륜과 후륜이 지면에 지지된 상태에서도 차체 하부(Chassis Underside)가 두 바퀴 사이의 높은 지형에 접근할 수 있다. 이러한 상호작용은 축간거리(Wheelbase), 지상고(Ground Clearance), 표면의 국부 곡률(Local Curvature)에 따라 달라진다. 로봇이 인접한 경사면을 등반할 수 있더라도 전이 구간에서는 차체 하부 접촉(Underside Contact)이 발생할 수 있다.

오목 지형 전이(Concave Terrain Transition)는 바퀴가 함몰부의 양쪽에 위치하는 동안 차량 차체가 낮은 지형 위를 가로지르는 상황을 형성하므로 서로 다른 기하학적 조건을 발생시킨다. 이러한 구성은 서스펜션 관절 운동 요구량(Suspension Articulation Requirement)을 증가시키고 불균일한 바퀴 하중(Unequal Wheel Loading)을 발생시킬 수 있다. 함몰부 치수(Depression Dimension)에 따라 개별 바퀴에서도 상당한 수직 변위(Vertical Displacement)가 발생할 수 있다. 정확한 평가에는 지형과 차량의 결합 형상(Combined Geometry)이 필요하다.

경사 및 횡경사 측정(Slope and Cross-Slope Measurement)은 관측 공간 규모(Spatial Scale of Observation)의 영향을 크게 받는다. 수 미터 구간에서 계산한 구배는 전체 경로의 기울기를 설명할 수 있지만 급격한 국부 변화를 감출 수 있다. 반대로 매우 짧은 간격의 샘플에서 계산한 구배는 표면 질감(Surface Texture)과 측정 잡음(Measurement Noise)에 민감할 수 있다. 적절한 평가 규모(Evaluation Scale)는 바퀴 직경(Wheel Diameter), 축간거리(Wheelbase), 윤거(Track Width), 의도된 운용 조건(Intended Operating Condition)을 반영해야 한다.

지형 측정 시스템(Terrain Measurement System)은 고도 격자(Elevation Grid), 점군(Point Cloud), 적합 평면(Fitted Plane), 재구성된 표면 메시(Reconstructed Surface Mesh)를 이용하여 경사를 추정할 수 있다. 국부 평면 적합(Local Plane Fitting)은 특정 주변 영역(Neighborhood)의 대표적인 기울기를 추정하는 데 유용하며, 프로파일 미분(Profile Differentiation)은 특정 경로를 따라 발생하는 변화를 포착한다. 주변 영역 크기(Neighborhood Size)의 선택은 결과적인 구배에 영향을 미친다. 작은 영역은 국부적인 세부 정보를 보존하고, 큰 영역은 더 평활한 추정값을 제공한다.

이산 고도 데이터(Discrete Elevation Data)로 경사를 추정할 때는 측정 불확실성(Measurement Uncertainty)을 고려해야 한다. 수평 측정 간격(Horizontal Measurement Interval)이 짧으면 작은 수직 오차(Vertical Error)도 상당한 각도 오차(Angular Error)를 발생시킬 수 있다. 센서 잡음(Sensor Noise), 가림 현상(Occlusion), 보정 부정확성(Calibration Inaccuracy), 불완전한 표면 재구성(Imperfect Surface Reconstruction)은 구배 추정값을 추가로 왜곡할 수 있다. 신뢰할 수 있는 지형 모델(Terrain Model)은 계산된 경사를 정확한 값으로 제시하기보다 측정 해상도와 불확실성을 함께 보고해야 한다.

경사와 기복의 기하학적 특성(Geometric Characteristic)은 그에 따른 기계적 결과(Mechanical Consequence)와 구분해야 한다. 지형 경사(Terrain Inclination)는 표면 방향을 설명하지만, 성공적인 통과(Successful Traversal)는 마찰(Friction), 바퀴-지면 견인력(Wheel-Ground Traction), 가용 구동 토크(Available Drive Torque), 차량 질량 분포(Vehicle Mass Distribution)에도 의존한다. 마찬가지로 횡경사 형상만으로는 전복 위험(Rollover Risk)을 독립적으로 결정할 수 없다. 안정성 평가(Stability Assessment)에는 차량 무게중심(Center of Gravity), 지지 형상(Support Geometry), 운용 조건(Operating Condition)이 필요하다.

자율주행(Autonomous Navigation)에서 경사 및 기복 데이터는 지형 인지 경로 계획(Terrain-Aware Route Planning)과 속도 선택(Speed Selection)을 지원할 수 있다. 경로 계획기(Route Planner)는 완만한 구배를 선호하거나 심한 횡방향 기울기를 회피하거나 단파장 기복(Short-Wavelength Undulation) 구간에서 속도를 낮출 수 있다. 이러한 결정은 보편적인 경사 임계값(Universal Slope Threshold)이 아니라 차량별 성능 한계(Vehicle-Specific Performance Limit)를 기반으로 해야 한다. 지형 형상은 입력 정보를 제공하고, 기계적 모델(Mechanical Model)은 이에 대응하는 운용 제약조건(Operational Constraint)을 결정한다.

복잡한 실외 환경(Complex Outdoor Environment)을 평가할 때는 종방향 경사(Longitudinal Slope), 횡경사(Cross-Slope), 표면 기복(Surface Undulation)을 함께 표현해야 한다. 로봇은 경사면을 오르면서 동시에 횡방향 기울기를 통과하고 국부적인 표면 파형(Surface Wave)을 경험할 수 있다. 이러한 복합 조건(Combined Condition)은 결합된 피치(Pitch), 롤(Roll), 수직 변위(Vertical Displacement)를 발생시킬 수 있다. 통합 3차원 지형 모델(Integrated Three-Dimensional Terrain Model)은 독립적인 1차원 프로파일(One-Dimensional Profile)보다 차량 자세를 분석하는 데 현실적인 기반을 제공한다.

지형 데이터셋(Terrain Dataset)은 고도 측정값(Elevation Measurement), 좌표 기준(Coordinate Reference), 구배 추정값(Gradient Estimate), 곡률 정보(Curvature Information), 분석에 사용된 공간 규모(Spatial Scale)를 보존해야 한다. 종방향 및 횡방향 경사 값은 평가 방향(Evaluation Direction)과 연결되어야 한다. 기복 진폭(Undulation Amplitude)과 파장(Wavelength)은 일관된 정의(Consistent Definition)를 사용하여 문서화해야 한다. 이러한 관행은 재현성(Reproducibility)을 향상시키고 서로 다른 로봇 플랫폼(Robotic Platform) 간 지형 측정 결과의 비교를 가능하게 한다.

공학적 검증(Engineering Validation)에는 대표적인 종방향 경사, 횡경사, 볼록 능선(Convex Crest), 오목 함몰부(Concave Depression), 복합 기복 표면(Combined Undulating Surface)이 포함되어야 한다. 측정된 차량 응답(Vehicle Response)은 피치, 롤, 서스펜션 변위, 지상고에 대한 예측값과 비교할 수 있다. 차이(Discrepancy)가 발생하면 지형 재구성(Terrain Reconstruction)이나 차량 모델링(Vehicle Modeling)의 한계가 드러날 수 있다. 서로 다른 속도와 적재 조건(Payload Condition)에서 반복 시험(Repeated Test)을 수행하면 이동 성능 평가(Mobility Assessment)의 신뢰도를 높일 수 있다.

종방향 경사(Slope), 횡경사(Cross-Slope), 표면 기복(Surface Undulation)은 자율이동로봇의 이동 성능 공학(Mobility Engineering)에 필수적인 기하학적 입력(Geometric Input)을 형성한다. 이들의 통합적인 특성화(Combined Characterization)는 바퀴-지면 상호작용(Wheel-Ground Interaction) 분석, 안정성 평가(Stability Evaluation), 서스펜션 설계(Suspension Design), 지형 의존적 자율주행(Terrain-Dependent Navigation)을 지원한다. 그러나 기하학적 정보만으로 전체 통과 능력(Traversal Capability)을 결정할 수는 없다. 신뢰할 수 있는 공학적 의사결정(Engineering Decision)을 위해서는 견인력(Traction), 차량 동역학(Vehicle Dynamics), 구조적 지상고(Structural Clearance), 검증된 운용 한계(Validated Operational Limit)를 통합해야 한다.

## 02.05 Surface Friction and Shear Strength Measurement

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

표면 마찰(Surface Friction)과 전단강도(Shear Strength)는 바퀴가 지면에 접선 방향 힘(Tangential Force)을 가할 때 발생하는 저항을 설명한다. 이러한 특성은 과도한 미끄러짐(Slip)이나 지반 파괴(Terrain Failure) 없이 구동력(Driving Force), 제동력(Braking Force), 조향력(Steering Force)을 전달할 수 있는지를 결정한다. 자율이동로봇(Autonomous Mobile Robot, AMR)에서 이러한 특성을 측정하는 것은 가용 견인력(Traction Availability), 경사면 이동 성능(Slope Mobility), 정지 성능(Stopping Performance), 다양한 표면에서의 운동 신뢰성(Motion Reliability)을 평가하는 데 필수적이다.

표면 마찰(Surface Friction)은 주로 접촉하는 재료 사이의 상대적인 미끄럼(Relative Sliding)에 대한 저항을 의미하며, 전단강도(Shear Strength)는 접선 응력(Tangential Stress)에 의한 재료의 변형(Deformation)이나 파괴(Failure)에 대한 저항을 설명한다. 단단한 포장도로(Rigid Pavement)에서는 타이어-표면 마찰(Tire-Surface Friction)이 주요 메커니즘인 경우가 많다. 반면 느슨한 토양(Loose Soil)이나 모래(Sand)에서는 견인력이 토양 내부 전단(Internal Soil Shearing), 입자 재배열(Particle Rearrangement), 다짐(Compaction), 바퀴 아래 지지 접촉 영역(Supporting Contact Region)의 형성에도 의존한다.

마찰계수(Coefficient of Friction)는 일반적으로 지정된 접촉 조건(Contact Condition)에서 한계 접선력(Limiting Tangential Force)과 수직하중(Normal Force)의 비율로 정의된다. 단순화된 관계는 μ = F/N으로 표현하며, 여기서 μ는 마찰계수, F는 접선력, N은 수직하중을 의미한다. 이 식은 예비 공학 계산(Preliminary Engineering Calculation)에 유용하지만, 실제 타이어-지면 상호작용(Tire-Ground Interaction)은 미끄럼(Slip), 접촉 압력(Contact Pressure), 재료 특성(Material Property), 온도(Temperature), 표면 상태(Surface Condition)에 따라 달라진다.

정지 마찰(Static Friction)은 거시적인 미끄럼(Macroscopic Sliding)이 시작되기 전의 저항을 설명하며, 운동 마찰(Kinetic Friction)은 미끄럼 운동 중의 저항을 나타낸다. 유연한 타이어(Compliant Tire)나 변형 가능한 지형(Deformable Terrain)에서는 두 상태 사이의 전이가 항상 급격하게 발생하지 않는다. 전체적인 미끄럼(Gross Sliding)이 발생하기 전에 타이어 변형(Tire Deformation)과 부분 미끄럼(Partial Slip)이 나타날 수 있다. 따라서 단일 마찰계수만으로는 구동 로봇 바퀴(Driven Robotic Wheel)의 힘 생성 거동(Force Generation Behavior)을 완전히 설명할 수 없다.

표면 질감(Surface Texture)은 미시적 및 거시적 접촉 메커니즘(Microscopic and Macroscopic Contact Mechanism)을 통해 마찰에 영향을 미친다. 미세한 질감(Fine Texture)은 국부 접착(Local Adhesion)과 고무 변형(Rubber Deformation)에 영향을 주며, 더 큰 표면 불규칙성(Surface Irregularity)은 기계적 맞물림(Mechanical Interlocking)과 히스테리시스 손실(Hysteresis Loss)에 기여한다. 따라서 매끄러운 콘크리트(Smooth Concrete), 거친 아스팔트(Rough Asphalt), 연마된 바닥(Polished Flooring), 자갈(Gravel)은 서로 다른 견인력 특성(Traction Characteristic)을 나타낼 수 있다. 표면 오염(Surface Contamination)은 기본 재료가 변하지 않더라도 이러한 메커니즘을 크게 변화시킬 수 있다.

물(Water), 기름(Oil), 먼지(Dust), 진흙(Mud), 얼음(Ice), 느슨한 입자(Loose Particle)는 로봇 바퀴에 제공되는 유효 마찰(Effective Friction)을 감소시키거나 변화시킬 수 있다. 건조한 표면(Dry Surface)에서 측정한 값이 젖거나 오염된 조건(Wet or Contaminated Condition)의 성능을 나타내지는 않는다. 이러한 영향은 타이어 트레드(Tire Tread), 고무 컴파운드(Rubber Compound), 접촉 압력(Contact Pressure), 운행 속도(Operating Speed)에 따라서도 달라진다. 따라서 지형 특성화(Terrain Characterization)에서는 각 표면 유형에 영구적인 마찰값을 부여하기보다 환경 조건(Environmental Condition)을 기록해야 한다.

강체 표면(Rigid Surface)의 마찰 측정(Friction Measurement)에는 제어된 미끄럼 시험(Controlled Sliding Test), 마찰 시험기(Tribometer), 경사면 시험법(Inclined-Plane Method), 계측 바퀴 시험(Instrumented Wheel Experiment)을 사용할 수 있다. 각 방법은 서로 다른 접촉 조건을 적용하므로 서로 다른 수치 결과를 생성할 수 있다. 미끄럼 시험편(Sliding Specimen)은 실제 타이어의 변형과 접촉 형상(Contact Geometry)을 반드시 재현하지는 않는다. 따라서 측정 방법은 의도된 로봇 적용 분야(Robotic Application)에 따라 선택하고 해당 시험 조건 내에서 해석해야 한다.

경사면 시험(Inclined-Plane Experiment)은 시험 물체(Test Body)가 측정된 경사각에서 미끄러지기 시작할 때 한계 정지 마찰(Limiting Static Friction)을 간단하게 추정하는 방법이다. 이상화된 조건(Idealized Condition)에서는 마찰계수를 μs = tan(θ)로 근사할 수 있으며, 여기서 θ는 임계 미끄럼 각도(Critical Sliding Angle)를 의미한다. 이 방법은 비교 재료 시험(Comparative Material Testing)에 유용하지만 구름 타이어 견인력(Rolling Tire Traction)을 직접 나타내지는 않는다. 시험 질량(Test Mass), 접촉 재료(Contact Material), 표면 준비(Surface Preparation), 미끄럼 방향(Sliding Direction)을 제어해야 한다.

계측 바퀴 시험(Instrumented Wheel Testing)은 종방향 힘(Longitudinal Force), 수직하중(Normal Load), 바퀴 토크(Wheel Torque), 회전 속도(Rotational Speed), 차량 속도(Vehicle Velocity)를 측정하여 실제 적용에 더 적합한 접근 방식을 제공한다. 이러한 측정값을 통해 바퀴 미끄럼(Wheel Slip)에 따른 견인력 거동(Traction Behavior)을 분석할 수 있다. 결과적인 힘-미끄럼 관계(Force-Slip Relationship)는 일반적으로 단일 마찰계수보다 더 많은 정보를 제공한다. 이를 통해 견인력 포화(Traction Saturation)의 시작점과 안정적인 운동 제어(Motion Control)에 적합한 운용 영역(Operating Region)을 식별할 수 있다.

구동 바퀴(Driven Wheel)의 종방향 슬립률(Longitudinal Slip Ratio)은 바퀴 원주 속도(Circumferential Wheel Speed)와 지면에 대한 차량 속도(Ground-Relative Vehicle Speed)의 차이를 나타낸다. 슬립률 정의에서는 구동 조건(Driving Condition)과 제동 조건(Braking Condition)을 구분하고 저속 운행(Low-Speed Operation)을 신중하게 처리해야 한다. 미끄럼이 증가한다고 해서 견인력이 항상 증가하는 것은 아니다. 일부 표면에서는 종방향 힘이 최대값에 도달한 뒤 감소하며, 변형 가능한 지형에서는 과도한 미끄럼이 지면 굴착(Excavation)과 점진적인 이동 성능 상실(Progressive Loss of Mobility)을 유발할 수 있다.

전단강도(Shear Strength)는 바퀴 아래의 지반 자체가 변형될 수 있을 때 특히 중요해진다. 토양(Soil)은 입자 사이의 마찰 상호작용(Frictional Interaction)과 해당되는 경우 점착 결합(Cohesive Bonding)을 통해 접선 방향 하중(Tangential Loading)에 저항한다. 일반적으로 사용되는 이상화 모델은 모어-쿨롱 관계(Mohr-Coulomb Relationship)인 τf = c + σ\' tan(φ)이며, 여기서 τf는 전단강도, c는 점착력(Cohesion), σ\'는 유효 수직응력(Effective Normal Stress), φ는 내부 마찰각(Internal Friction Angle)을 의미한다. 이러한 매개변수는 토양 상태(Soil State)와 배수 조건(Drainage Condition)에 따라 달라진다.

점착력(Cohesion)은 토양 입자 사이의 결합이나 인력(Bonding or Attraction)과 관련된 전단 저항(Shear Resistance)을 나타내며, 내부 마찰각(Internal Friction Angle)은 입자 간 마찰(Interparticle Friction)과 재배열(Rearrangement)에 따른 저항을 설명한다. 건조한 입상 모래(Dry Granular Sand)는 일반적으로 실제 점착력(True Cohesion)이 제한적이지만, 점착성 토양(Cohesive Soil)은 상당한 겉보기 또는 유효 결합(Apparent or Effective Bonding)을 형성할 수 있다. 수분(Moisture), 밀도(Density), 입자 크기(Particle Size), 응력 이력(Stress History)은 두 매개변수 모두에 영향을 미치므로 현장 특성화(Field Characterization)가 필요하다.

직접 전단 시험(Direct Shear Testing)은 토양 전단강도 매개변수(Soil Shear Strength Parameter)를 추정하는 일반적인 실험실 방법(Laboratory Method)이다. 준비된 토양 시편(Soil Specimen)에 제어된 수직하중(Controlled Normal Load)을 가한 다음, 변위(Displacement)와 저항력(Resisting Force)을 기록하면서 전단을 발생시킨다. 서로 다른 수직응력(Normal Stress)에서 시험을 반복하면 전단강도 포락선(Shear Strength Envelope)을 추정할 수 있다. 결과는 시편 준비(Specimen Preparation), 배수 조건(Drainage Condition), 전단 속도(Shearing Rate), 채취한 재료의 대표성(Representativeness)에 따라 달라진다.

현장 전단 측정(Field Shear Measurement)에는 휴대용 전단 장치(Portable Shear Device), 적합한 점착성 토양에 대한 베인 전단 시험(Vane Shear Test), 계측 관입 및 견인력 시험(Instrumented Penetration and Traction Experiment)을 사용할 수 있다. 이러한 접근 방식은 실제 운용 조건에 더 가까운 정보를 제공하지만 국부적 불균질성(Local Heterogeneity)과 시험 형상(Test Geometry)의 영향을 받을 수 있다. 모든 지형 유형에 보편적으로 적합한 단일 측정 기술은 존재하지 않는다. 시험 선택은 주요 메커니즘이 표면 미끄럼(Surface Sliding)인지 내부 토양 파괴(Internal Soil Failure)인지에 따라 결정해야 한다.

변형 가능한 지형(Deformable Terrain)에서 바퀴-지면 견인력(Wheel-Ground Traction)은 토양 변위(Soil Displacement)가 증가함에 따라 접촉 영역(Contact Region) 전체에서 전단응력(Shear Stress)이 형성되는 방식에 의존한다. 야노시-하나모토 관계(Janosi-Hanamoto Relationship)는 이러한 과정을 τ = τmax[1 − exp(−j/K)]로 설명하는 데 자주 사용되며, 여기서 j는 전단 변위(Shear Displacement), K는 전단 변형 매개변수(Shear Deformation Parameter)를 의미한다. 이 모델은 가용 토양 전단 저항(Available Soil Shear Resistance)을 견인력 발현(Mobilization of Traction)에 필요한 변형과 연결한다.

수직 압력(Normal Pressure)과 전단 저항(Shear Resistance)은 바퀴 하중(Wheel Loading)이 접촉 면적(Contact Area), 토양 다짐(Soil Compaction), 국부 응력 분포(Local Stress Distribution)에 영향을 미치므로 서로 결합되어 있다. 수직하중이 증가하면 가용 전단력(Available Shear Force)이 증가할 수 있지만, 동시에 침하(Sinkage)와 운동 저항(Motion Resistance)도 증가할 수 있다. 따라서 무거운 로봇이 연약 지형(Soft Terrain)에서 반드시 더 우수한 이동 성능을 확보하는 것은 아니다. 하중 분포(Load Distribution), 접촉 압력(Contact Pressure), 토양 지지력(Soil Bearing Capacity) 사이의 균형을 평가해야 한다.

표면 마찰(Surface Friction)과 전단강도(Shear Strength)는 횡방향 이동 성능(Lateral Mobility)과 조향(Steering)에도 영향을 미친다. 회전 중 바퀴는 종방향 구동력 또는 제동력을 발생시키면서 횡방향 힘(Lateral Force)도 생성해야 한다. 이러한 요구는 가용 접촉력 용량(Available Contact Force Capacity)을 공유한다. 느슨한 지형(Loose Terrain)에서는 횡방향 저항(Lateral Resistance)이 단순한 미끄럼 마찰보다 토양 변위(Soil Displacement)와 측벽 효과(Sidewall Effect)에 의해 발생할 수 있다. 따라서 조향 성능(Steering Performance)은 복합 하중 조건(Combined Loading Condition)에서 평가해야 한다.

측정 불확실성(Measurement Uncertainty)은 센서 보정(Sensor Calibration), 힘 분해능(Force Resolution), 접촉 변동성(Contact Variability), 표면 불균질성(Surface Heterogeneity), 변화하는 환경 조건(Environmental Condition)에서 발생한다. 반복 시험(Repeated Test)은 단일 공칭값(Nominal Value)만 보고하기보다 측정된 특성의 분포(Distribution)를 포착해야 한다. 수분과 다짐 상태가 짧은 거리에서도 달라질 수 있는 실외 환경에서는 공간 샘플링(Spatial Sampling)이 특히 중요하다. 견인력 한계(Traction Limit)가 운용 안전성(Operational Safety)에 영향을 미치는 경우 보수적인 추정값(Conservative Estimate)이 필요할 수 있다.

지형 데이터베이스(Terrain Database)는 표면 분류(Surface Classification), 수분 조건(Moisture Condition), 온도(Temperature), 수직응력(Normal Stress), 시험 방법(Test Method), 바퀴 또는 시편 특성(Wheel or Specimen Characteristic)과 함께 마찰 및 전단 측정값을 보존해야 한다. 서로 다른 절차로 얻은 마찰계수(Friction Coefficient)를 상호 교환 가능한 값으로 가정해서는 안 된다. 마찬가지로 토양 점착력(Soil Cohesion)과 내부 마찰각(Internal Friction Angle)은 측정 당시의 조건과 연결되어 있어야 한다. 추적 가능한 기록(Traceable Record)은 시뮬레이션 보정(Simulation Calibration)과 의미 있는 비교를 지원한다.

자율주행(Autonomous Navigation)에서 측정된 마찰과 전단강도는 경사 한계(Slope Limit), 제동 거리(Braking Distance), 속도 제한(Speed Restriction), 지형 의존적 경로 선택(Terrain-Dependent Route Selection)에 활용될 수 있다. 로봇이 기하학적으로 경로를 통과할 수 있더라도 안전하게 등반하거나 정지하거나 조향하기 위한 견인력이 부족할 수 있다. 기계적 표면 특성(Mechanical Surface Property)을 고도 형상(Elevation Geometry)과 통합하면 지형 통과 가능성(Traversability)을 더욱 완전하게 평가할 수 있다. 운용 한계(Operational Limit)는 불확실성과 변화하는 지형 조건을 반영해야 한다.

공학적 검증(Engineering Validation)에서는 대표적인 표면과 환경 상태(Environmental State)에 걸쳐 예측 견인력(Predicted Traction)을 계측 차량 시험(Instrumented Vehicle Test) 결과와 비교해야 한다. 측정 항목에는 바퀴 토크(Wheel Torque), 종방향 힘(Longitudinal Force), 슬립률(Slip Ratio), 침하(Sinkage), 정지 거리(Stopping Distance), 조향 응답(Steering Response)이 포함될 수 있다. 예측과 관측 거동 사이의 차이는 마찰 가정(Friction Assumption)이나 토양 모델(Soil Model)의 한계를 식별하는 데 도움이 된다. 제어된 하중 조건(Controlled Loading Condition)에서 반복 시험을 수행하면 결과적인 이동 성능 포락선(Mobility Envelope)의 신뢰도를 높일 수 있다.

표면 마찰(Surface Friction)과 전단강도 측정(Shear Strength Measurement)은 지형 형상 특성화(Terrain Geometry Characterization)를 보완하는 기계적 정보를 제공한다. 고도 프로파일(Elevation Profile)이 바퀴가 지면의 어느 위치에 접촉하는지를 설명한다면, 마찰과 전단 특성(Friction and Shear Property)은 이러한 접촉을 통해 힘을 얼마나 효과적으로 전달할 수 있는지를 결정한다. 따라서 신뢰할 수 있는 자율이동로봇 설계(Autonomous Mobile Robot Design)에는 기하학적 및 기계적 지형 근거(Geometric and Mechanical Terrain Evidence)를 모두 확보하고, 이를 바퀴 특성(Wheel Characteristic), 차량 동역학(Vehicle Dynamics), 검증된 운용 제약조건(Validated Operating Constraint)과 통합해야 한다.

## 02.06 Terrain Sensing and 3D Surface Reconstruction

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 센싱(Terrain Sensing)과 3차원 표면 재구성(Three-Dimensional Surface Reconstruction)은 자율이동로봇(Autonomous Mobile Robot, AMR)이 운용 환경을 해석하는 데 필요한 기하학적 정보(Geometric Information)를 제공한다. 이러한 과정은 센서 관측값(Sensor Observation)을 지면 고도(Ground Elevation), 경사(Slope), 거칠기(Roughness), 장애물(Obstacle), 표면 연속성(Surface Continuity)에 대한 공간적 표현(Spatial Representation)으로 변환한다. 신뢰할 수 있는 재구성은 이동 성능 평가(Mobility Assessment), 경로 계획(Route Planning), 바퀴-지면 상호작용(Wheel-Ground Interaction) 분석, 안전한 통과를 제한할 수 있는 지형 특성의 식별을 지원한다.

지형 센싱(Terrain Sensing)은 탑재형 또는 외부 센서(Onboard or External Sensor)에서 수집한 거리(Distance), 방향(Direction), 표면 외관(Surface Appearance)의 측정으로 시작된다. 일반적인 기술에는 라이다(LiDAR), 스테레오 카메라(Stereo Camera), 구조광 센서(Structured-Light Sensor), 비행시간 카메라(Time-of-Flight Camera), 측량 장비(Surveying Instrument)가 포함된다. 각 기술은 측정 거리(Measurement Range), 공간 해상도(Spatial Resolution), 정확도(Accuracy), 환경적 강건성(Environmental Robustness)에서 서로 다른 특성을 제공한다. 따라서 센서 선택은 지형 규모(Terrain Scale)와 운용 조건(Operational Condition)을 반영해야 한다.

라이다(LiDAR)는 반사된 레이저 신호(Reflected Laser Signal)를 분석하여 거리를 측정하고, 3차원 점군(Three-Dimensional Point Cloud)으로 변환할 수 있는 공간 관측값(Spatial Observation)을 생성한다. 회전형 라이다(Rotating LiDAR)와 고체형 라이다(Solid-State LiDAR)는 서로 다른 스캐닝 패턴(Scanning Pattern)과 시야각(Field of View)을 제공한다. 성능은 측정 거리, 각도 해상도(Angular Resolution), 반사율(Reflectivity), 입사각(Incidence Angle)에 따라 달라진다. 반사성이 강하거나 흡수성이 높거나 부분적으로 가려진 표면에서는 희소한 반사 신호(Sparse Return)나 관측 누락(Missing Observation)이 발생할 수 있다.

스테레오 비전(Stereo Vision)은 알려진 기준선 거리(Baseline)만큼 떨어진 카메라에서 관측한 대응 영상 특징(Corresponding Image Feature)을 이용하여 깊이(Depth)를 추정한다. 그 효과는 카메라 보정(Camera Calibration), 영상 질감(Image Texture), 조명(Illumination), 특징 정합(Feature Matching)의 정확도에 따라 달라진다. 반복적인 패턴(Repetitive Pattern), 질감이 부족한 표면(Weak-Texture Surface), 강한 반사(Strong Reflection)는 신뢰할 수 없는 깊이 추정값을 발생시킬 수 있다. 스테레오 재구성(Stereo Reconstruction)은 밀집된 지형 정보(Dense Terrain Information)를 제공할 수 있지만, 일반적으로 관측 거리가 증가할수록 불확실성(Uncertainty)도 증가한다.

구조광 카메라(Structured-Light Camera)와 비행시간 카메라(Time-of-Flight Camera)는 깊이 측정(Depth Measurement)을 획득하는 대체 방법을 제공한다. 구조광 시스템(Structured-Light System)은 투사된 패턴(Projected Pattern)으로부터 표면 형상(Surface Geometry)을 추론하며, 비행시간 센서(Time-of-Flight Sensor)는 빛의 전파 특성(Light Propagation Characteristic)을 이용하여 거리를 추정한다. 이러한 기술은 근거리 지형 검사(Short-Range Terrain Inspection)에 효과적일 수 있다. 그러나 강한 햇빛(Strong Sunlight), 다중경로 반사(Multipath Reflection), 제한된 측정 거리(Limited Range), 표면 광학 특성(Surface Optical Property)은 측정 신뢰성을 감소시킬 수 있다.

센서 배치(Sensor Placement)는 관측할 수 있는 지형 영역(Terrain Region)에 큰 영향을 미친다. 장착 높이(Mounting Height), 관측 각도(Viewing Angle), 시야각(Field of View), 기계적 진동(Mechanical Vibration)은 가시성(Visibility)과 측정 품질(Measurement Quality)에 영향을 준다. 전방 지향 센서(Forward-Facing Sensor)는 접근하는 장애물을 감지할 수 있지만 차체 바로 아래의 지면은 관측하지 못할 수 있다. 여러 센싱 방향(Multiple Sensing Direction)이나 상호 보완적인 센서 위치(Complementary Sensor Location)를 활용하면 사각지대(Blind Region)를 줄이고 지형 재구성의 완전성(Completeness)을 향상시킬 수 있다.

서로 다른 센서와 관측 시점(Observation Time)의 측정값을 결합하려면 좌표 변환(Coordinate Transformation)이 필수적이다. 원시 센서 좌표(Raw Sensor Coordinate)는 일관된 로봇 좌표계(Robot Reference Frame), 국부 좌표계(Local Reference Frame), 전역 좌표계(Global Reference Frame)로 변환해야 한다. 이 과정에는 정확한 외부 파라미터 보정(Extrinsic Calibration)과 차량 위치(Position) 및 방향(Orientation)에 대한 정보가 필요하다. 센서 장착 매개변수(Sensor Mounting Parameter)나 추정된 로봇 자세(Robot Attitude)의 오차는 재구성된 지형 표면에 체계적인 왜곡(Systematic Distortion)을 발생시킬 수 있다.

로봇 위치 추정(Robot Localization)과 운동 추정(Motion Estimation)은 누적된 지형 관측값(Accumulated Terrain Observation)의 일관성에 영향을 미친다. 오도메트리(Odometry), 관성 측정(Inertial Measurement), 시각 추적(Visual Tracking), 동시적 위치 추정 및 지도 작성(Simultaneous Localization and Mapping, SLAM)은 연속 스캔(Successive Scan)을 정합하는 데 필요한 변환 정보를 제공할 수 있다. 위치 추정 드리프트(Localization Drift)는 중복 표면(Duplicated Surface)이나 인위적인 고도 불연속(Artificial Elevation Discontinuity)을 발생시킬 수 있다. 따라서 긴 주행 거리에 걸친 지형 재구성에는 정확한 동기화(Synchronization)와 정합(Registration)이 필요하다.

3차원 점군(Three-Dimensional Point Cloud)은 측정된 표면 위치(Surface Location)를 이산적인 공간 샘플(Discrete Spatial Sample)로 표현한다. 점군은 미리 정의된 표면 모델(Predetermined Surface Model) 없이 불규칙한 지형 형상(Irregular Terrain Geometry)을 보존한다. 그러나 점 밀도(Point Density)는 센서 거리(Sensor Distance), 관측 방향(Viewing Direction), 가림 현상(Occlusion)에 따라 달라질 수 있다. 원시 측정값(Raw Measurement)에는 이상치(Outlier)와 비지면 객체(Non-Ground Object)도 포함될 수 있다. 따라서 데이터를 일관된 기하학적 평가(Geometric Evaluation)에 활용하려면 전처리(Preprocessing)가 필요하다.

점군 전처리(Point Cloud Preprocessing)에는 일반적으로 이상치 제거(Outlier Rejection), 거리 필터링(Range Filtering), 운동 보상(Motion Compensation), 공간 다운샘플링(Spatial Downsampling)이 포함된다. 이러한 작업은 계산 효율성(Computational Efficiency)을 높이고 측정 인공물(Measurement Artifact)을 줄인다. 그러나 과도한 필터링(Excessive Filtering)은 좁은 도랑(Narrow Trench), 날카로운 연석(Sharp Curb), 작은 표면 불규칙성(Small Surface Irregularity)을 제거할 수 있다. 따라서 처리 매개변수(Processing Parameter)는 로봇이 감지하고 평가해야 하는 최소 지형 특성 크기(Minimum Terrain Feature Size)에 따라 선택해야 한다.

지면 분할(Ground Segmentation)은 지지 표면(Supporting Surface)에 속하는 지형 관측값과 그렇지 않은 객체를 분리한다. 국부 평면 적합(Local Plane Fitting), 고도 연속성(Elevation Continuity), 표면 법선(Surface Normal), 기하학적 군집화(Geometric Clustering)는 이러한 과정을 지원할 수 있다. 급경사(Steep Slope), 잔해(Rubble), 식생(Vegetation), 불규칙한 건설 현장 표면(Irregular Construction Surface)에서는 구분이 어려워진다. 잘못된 분할(Incorrect Segmentation)은 통과 가능한 지면을 장애물로 분류하거나 지지되지 않는 영역(Unsupported Region)을 안전한 지형으로 잘못 판단하게 만들 수 있다.

고도 지도(Elevation Map)는 2차원 수평 격자(Two-Dimensional Horizontal Grid) 위에 지형 높이(Terrain Height)를 표현한다. 각 격자 셀(Grid Cell)은 대표 고도(Representative Elevation), 분산(Variance), 관측 횟수(Observation Count), 신뢰도 값(Confidence Value)을 저장할 수 있다. 이러한 구조는 효율적인 경사 추정(Slope Estimation), 거칠기 계산(Roughness Calculation), 국부 통과 가능성 분석(Local Traversability Analysis)을 지원한다. 그러나 일반적인 단일 높이 표현(Single-Height Representation)은 수직 벽(Vertical Wall), 돌출 구조물(Overhang), 동일한 수평 위치에 존재하는 여러 표면(Multiple Surface)을 완전히 설명할 수 없다.

디지털 고도 모델(Digital Elevation Model)과 국부 높이 지도(Local Height Map)는 대상 차량(Target Vehicle)에 적합한 해상도로 구축해야 한다. 거친 격자(Coarse Grid)는 좁은 틈(Narrow Gap)과 급격한 고도 전이(Abrupt Elevation Transition)를 감출 수 있으며, 지나치게 세밀한 격자(Fine Grid)는 메모리 사용량(Memory Consumption)과 잡음 민감도(Noise Sensitivity)를 증가시킨다. 격자 해상도(Grid Resolution)는 바퀴 직경(Wheel Diameter), 윤거(Track Width), 지상고(Ground Clearance), 최소 관련 장애물 크기(Smallest Relevant Obstacle)와 연계해야 한다. 미확인 셀(Unknown Cell)은 평탄한 지면으로 확인된 셀(Confirmed Flat Ground)과 구분되어야 한다.

표면 메시 재구성(Surface Mesh Reconstruction)은 공간 샘플(Spatial Sample)을 연결하여 연속적인 기하학적 표현(Continuous Geometric Representation)을 생성한다. 삼각형 메시(Triangular Mesh)는 경사(Slope), 능선(Ridge), 함몰부(Depression), 불규칙한 장애물 경계(Irregular Obstacle Boundary)를 보존하면서 기하학적 교차 계산(Geometric Intersection Calculation)을 지원할 수 있다. 메시 품질(Mesh Quality)은 점 밀도(Point Density), 표면 추정(Surface Estimation), 연결성 가정(Connectivity Assumption)에 따라 달라진다. 관측 누락 영역(Missing Observation)을 보간(Interpolation)하면 특히 도랑이나 깊은 틈 위에 인위적인 지지 표면(Artificial Supporting Surface)이 생성될 수 있다.

복셀 표현(Voxel Representation)은 3차원 공간을 체적 셀(Volumetric Cell)로 분할하며, 점유 영역(Occupied Region), 자유 공간(Free Space), 미확인 영역(Unknown Region)을 표현할 수 있다. 이는 지형에 수직 구조물(Vertical Structure), 복잡한 장애물(Complex Obstacle), 여러 표면 층(Multiple Surface Layer)이 포함된 경우 유용하다. 점유 격자(Occupancy Grid)와 부호 있는 거리 표현(Signed Distance Representation)은 공간 구조(Spatial Structure)를 설명하는 대체 방법을 제공한다. 계산 요구량(Computational Requirement)은 해상도(Resolution), 지도화된 공간 체적(Mapped Volume), 선택된 갱신 전략(Update Strategy)에 따라 달라진다.

표면 법선(Surface Normal)과 곡률(Curvature)은 인접한 점(Neighboring Point)이나 재구성된 메시 요소(Reconstructed Mesh Element)로부터 추정할 수 있다. 표면 법선은 경사(Slope)와 횡경사(Cross-Slope) 분석을 위한 국부 방향 정보(Local Orientation Information)를 제공하며, 곡률은 표면 방향의 변화(Change in Surface Direction)를 설명한다. 이러한 추정값의 신뢰성은 주변 영역 크기(Neighborhood Size)와 측정 잡음(Measurement Noise)에 따라 달라진다. 작은 주변 영역은 국부 특성(Local Feature)을 보존하지만 희소하거나 불규칙하게 샘플링된 지형에서는 불안정한 추정값을 생성할 수 있다.

지형 거칠기(Terrain Roughness)는 적합 평면(Fitted Plane)이나 기준 표면(Reference Surface)에 대한 고도 잔차(Elevation Residual)로부터 계산할 수 있다. 이러한 측정값은 바퀴 및 서스펜션 운동(Wheel and Suspension Motion)을 가진할 수 있는 국부 편차(Local Deviation)를 설명한다. 그러나 거칠기 값(Roughness Value)은 공간 윈도(Spatial Window), 필터링 방법(Filtering Method), 측정 해상도(Measurement Resolution)에 따라 달라진다. 한 규모에서 매끄럽게 분류된 표면도 다른 규모에서는 상당한 불규칙성을 포함할 수 있다. 분석 규모(Analysis Scale)는 의도된 이동 성능 평가(Mobility Assessment)와 일치해야 한다.

동적 지형 재구성(Dynamic Terrain Reconstruction)은 로봇이 환경을 이동하면서 반복적으로 관측하는 과정을 필요로 한다. 새로운 측정값은 이전에 가려졌던 지면(Previously Occluded Ground)을 드러내거나 기하학적 신뢰도(Geometric Confidence)를 향상시키거나 이동 객체(Moving Object) 및 표면 변형(Surface Deformation)에 따른 변화를 식별할 수 있다. 지형 모델(Terrain Model)을 갱신하려면 최신 관측값(Recent Observation)과 누적된 근거(Accumulated Evidence) 사이의 균형을 유지해야 한다. 운용 환경이 변화하는 경우 오래된 측정값(Outdated Measurement)을 영구적으로 유효한 정보로 취급해서는 안 된다.

실시간 지형 센싱(Real-Time Terrain Sensing)은 처리 지연 시간(Processing Latency), 메모리(Memory), 계산 자원(Computational Resource)에 제약을 받는다. 밀집 점군(Dense Point Cloud)과 고해상도 표면 모델(High-Resolution Surface Model)은 임베디드 로봇 컴퓨터(Embedded Robotic Computer)의 처리 능력을 초과할 수 있다. 실제 시스템은 넓은 영역에 낮은 해상도의 정보를 저장하면서 상세한 국부 지도(Detailed Local Map)를 유지하는 경우가 많다. 이러한 다중 해상도 접근 방식(Multiresolution Approach)은 전체 환경에 균일한 세부 정보를 요구하지 않으면서 즉각적인 장애물 평가(Immediate Obstacle Assessment)를 지원한다.

센서 융합(Sensor Fusion)은 상호 보완적인 측정 특성(Complementary Measurement Characteristic)을 결합하여 지형 재구성(Terrain Reconstruction)을 개선할 수 있다. 라이다(LiDAR)는 신뢰할 수 있는 기하학적 거리 관측(Geometric Range Observation)을 제공할 수 있으며, 카메라(Camera)는 밀집된 외관 정보(Dense Appearance Information)와 의미적 맥락(Semantic Context)을 제공한다. 관성 센서(Inertial Sensor)는 차량 운동(Vehicle Motion)과 방향 변화(Orientation Change)를 보상하는 데 도움이 된다. 융합 성능(Fusion Performance)은 보정(Calibration), 동기화(Synchronization), 불확실성 모델링(Uncertainty Modeling), 서로 다른 환경 조건에서 수집한 측정값의 호환성(Compatibility)에 따라 달라진다.

재구성 불확실성(Reconstruction Uncertainty)은 지도 생성(Map Generation) 과정에서 제거하지 않고 기하학적 추정값(Geometric Estimate)과 함께 유지해야 한다. 고도 분산(Elevation Variance), 점 밀도(Point Density), 관측 각도(Observation Angle), 정합 품질(Registration Quality), 센서 신뢰도(Sensor Confidence)는 개별 지형 영역의 신뢰성을 나타낼 수 있다. 가려졌거나 충분히 관측되지 않은 영역(Occluded or Insufficiently Observed Region)은 명시적으로 식별해야 한다. 불확실한 형상(Uncertain Geometry)을 보수적으로 처리하는 것은 절벽(Cliff), 틈(Gap), 급경사(Steep Slope), 좁은 통로(Narrow Passage) 주변에서 특히 중요하다.

재구성된 지형(Reconstructed Terrain)의 검증(Validation)에는 독립적인 기준 측정값(Independent Reference Measurement)이나 제어된 기하학적 표적(Controlled Geometric Target)과의 비교가 필요하다. 측량된 표면(Surveyed Surface), 보정된 단차(Calibrated Step), 알려진 경사(Known Slope), 측정된 도랑(Measured Trench)은 체계적 오차(Systematic Error)와 해상도 한계(Resolution Limitation)를 드러낼 수 있다. 평가에서는 고도 정확도(Elevation Accuracy), 장애물 감지(Obstacle Detection), 표면 완전성(Surface Completeness), 재구성 일관성(Reconstruction Consistency)을 고려해야 한다. 서로 다른 조명(Lighting), 날씨(Weather), 진동(Vibration), 주행 조건(Travel Condition)에서 시험하면 운용 성능(Operational Performance)에 대한 신뢰도를 높일 수 있다.

지형 센싱(Terrain Sensing)과 3차원 표면 재구성(Three-Dimensional Surface Reconstruction)은 자율 이동 의사결정(Autonomous Mobility Decision)을 위한 기하학적 기반(Geometric Foundation)을 확립한다. 그 결과물은 물리적 지형 관측(Physical Terrain Observation)을 경사 분석(Slope Analysis), 장애물 평가(Obstacle Assessment), 차량 지상고 평가(Vehicle Clearance Evaluation), 통과 가능성 모델링(Traversability Modeling)과 연결한다. 신뢰할 수 있는 성능을 확보하려면 적절한 센서(Appropriate Sensor), 보정된 좌표 변환(Calibrated Transformation), 신중한 표면 표현(Surface Representation), 명시적인 불확실성 관리(Uncertainty Management)가 필요하다. 이러한 요소는 지형 모델이 공학적 분석(Engineering Analysis)과 안전한 로봇 운용(Safe Robotic Operation)을 지원하도록 한다.

## 02.07 Terrain Measurement Uncertainty and Data Quality

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 측정 불확실성(Terrain Measurement Uncertainty)과 데이터 품질(Data Quality)은 기하학적 및 기계적 관측값(Geometric and Mechanical Observation)이 실제 지면 조건(Actual Ground Condition)을 얼마나 신뢰성 있게 나타내는지를 결정한다. 자율이동로봇(Autonomous Mobile Robot, AMR)은 이러한 측정값을 이용하여 경사(Slope), 거칠기(Roughness), 장애물 치수(Obstacle Dimension), 표면 마찰(Surface Friction), 통과 가능성(Traversability)을 추정한다. 부정확하거나 불완전한 데이터는 잘못된 이동 성능 예측(Mobility Prediction)을 발생시킬 수 있다. 따라서 공학적 평가(Engineering Assessment)에서는 측정값뿐 아니라 불확실성, 공간적 관측 범위(Spatial Coverage), 운용 의사결정(Operational Decision)에 대한 적합성도 평가해야 한다.

측정 불확실성(Measurement Uncertainty)은 이용 가능한 정보를 바탕으로 측정량(Measurand)에 합리적으로 부여할 수 있는 값의 범위를 설명한다. 이는 측정값과 적절한 기준값(Reference Value) 사이의 차이를 나타내는 측정 오차(Measurement Error)와 구별된다. 실제 지형 조건의 참값(True Value)을 정확하게 알기 어려우므로 센서 특성(Sensor Characteristic), 보정 근거(Calibration Evidence), 환경적 영향(Environmental Effect), 반복 관측(Repeated Observation)을 바탕으로 불확실성을 추정해야 한다.

무작위 오차(Random Error)는 유사한 조건에서 반복 측정한 결과 사이에 변동을 발생시키며, 계통 오차(Systematic Error)는 보정(Calibration), 센서 정렬(Sensor Alignment), 측정 절차(Measurement Procedure)와 관련된 지속적인 편차를 발생시킨다. 무작위 변동(Random Variation)은 반복 관측과 통계적 추정(Statistical Estimation)을 통해 감소시킬 수 있다. 반면 계통 오차는 반복 측정값을 평균하더라도 재구성된 지형 형상(Reconstructed Terrain Geometry)에 미치는 영향이 반드시 제거되지는 않으므로 원인을 식별하고 보정해야 한다.

지형 센싱 불확실성(Terrain Sensing Uncertainty)은 거리 측정 잡음(Range Noise), 각도 해상도(Angular Resolution), 표면 반사율(Surface Reflectivity), 입사각(Incidence Angle), 센서 진동(Sensor Vibration), 환경 간섭(Environmental Interference) 등 여러 상호작용하는 원인에서 발생한다. 라이다(LiDAR), 스테레오 비전(Stereo Vision), 깊이 카메라(Depth Camera)는 서로 다른 오차 특성(Error Characteristic)을 나타낸다. 성능은 관측 거리(Observation Distance), 조명(Illumination), 수분(Moisture), 표면 재료(Surface Material)에 따라 달라질 수 있다. 신뢰할 수 있는 불확실성 모델(Uncertainty Model)은 센싱 기술과 운용 조건을 반영해야 한다.

센서 보정(Sensor Calibration)은 측정 신호(Measured Signal)와 물리량(Physical Quantity) 사이의 관계를 확립한다. 내부 보정(Intrinsic Calibration)은 내부 측정 매개변수(Internal Measurement Parameter)를 다루며, 외부 보정(Extrinsic Calibration)은 로봇에 대한 센서의 위치(Position)와 방향(Orientation)을 결정한다. 이러한 매개변수의 오차는 재구성된 고도(Reconstructed Elevation)와 장애물 위치(Obstacle Location)를 왜곡할 수 있다. 보정 기록(Calibration Record)에는 절차(Procedure), 기준 계측기(Reference Instrument), 환경 조건(Environmental Condition), 측정 안정성(Measurement Stability)에 대한 근거가 포함되어야 한다.

좌표 변환(Coordinate Transformation)은 지형 관측값을 센서 좌표계(Sensor Reference Frame), 로봇 좌표계(Robot Reference Frame), 국부 좌표계(Local Reference Frame), 전역 좌표계(Global Reference Frame) 사이에서 변환할 때 추가적인 불확실성을 발생시킨다. 위치 및 방향 오차(Position and Orientation Error)는 재구성된 표면 좌표(Surface Coordinate)로 전파될 수 있다. 작은 각도 오차(Angular Error)도 관측 거리가 길어지면 상당한 고도 편차(Elevation Discrepancy)를 발생시킬 수 있다. 정확한 변환에는 일관된 좌표 규약(Coordinate Convention), 신뢰할 수 있는 위치 추정(Localization), 적절한 자세 불확실성 전파(Pose Uncertainty Propagation)가 필요하다.

시간 동기화(Temporal Synchronization)는 이동 플랫폼(Moving Platform)에서 측정값을 수집할 때 필수적이다. 센서 타임스탬프(Sensor Timestamp), 차량 운동 추정값(Vehicle Motion Estimate), 액추에이터 상태(Actuator State) 사이의 시간 차이는 공간적 정렬 오차(Spatial Misalignment)를 발생시킬 수 있다. 빠른 차량 회전(Rapid Vehicle Rotation)이나 진동(Vibration)은 이러한 오차를 증폭시킬 수 있다. 하드웨어 동기화(Hardware Synchronization), 타임스탬프 검증(Timestamp Validation), 운동 보상(Motion Compensation)은 재구성 일관성(Reconstruction Consistency)을 향상시킬 수 있다. 데이터 품질 평가에는 전체 측정 시스템의 시간 정확도(Timing Accuracy)가 포함되어야 한다.

공간 해상도(Spatial Resolution)는 측정 시스템이 신뢰성 있게 구별할 수 있는 최소 지형 특성(Smallest Terrain Feature)을 결정한다. 거친 샘플링(Coarse Sampling)은 좁은 틈(Narrow Gap), 날카로운 연석(Sharp Curb), 국부 함몰부(Localized Depression)를 감출 수 있다. 세밀한 샘플링(Fine Sampling)은 더 많은 기하학적 세부 정보(Geometric Detail)를 제공하지만 잡음 민감도(Noise Sensitivity)와 처리 요구량(Processing Requirement)을 증가시킬 수 있다. 측정 해상도는 바퀴 치수(Wheel Dimension), 지상고(Ground Clearance), 예상 장애물 크기(Expected Obstacle Size), 의도된 공학적 분석(Engineering Analysis)에 따라 선택해야 한다.

공간적 관측 범위(Spatial Coverage)는 관심 지형(Terrain of Interest)이 어느 정도 관측되었는지를 설명한다. 가림 현상(Occlusion), 제한된 센서 시야각(Limited Sensor Field of View), 불충분한 스캔 밀도(Insufficient Scan Density), 접근 불가능한 영역(Inaccessible Region)은 측정 누락(Missing Measurement)을 발생시킬 수 있다. 미확인 지형(Unknown Terrain)을 자동으로 평탄하거나 통과 가능한 지면으로 해석해서는 안 된다. 관측 범위 지도(Coverage Map)와 관측 횟수(Observation Count)는 특히 위험한 지형 불연속 구간(Hazardous Terrain Discontinuity) 주변에서 확인된 형상(Confirmed Geometry)과 추론되거나 관측되지 않은 영역(Inferred or Unobserved Region)을 구분하는 데 도움이 된다.

점군 품질(Point Cloud Quality)은 측정 밀도(Measurement Density), 기하학적 일관성(Geometric Consistency), 이상치 발생 빈도(Outlier Frequency), 정합 정확도(Registration Accuracy)에 따라 달라진다. 희소하거나 불규칙한 샘플링(Sparse or Irregular Sampling)은 표면 법선(Surface Normal)과 곡률(Curvature) 추정의 신뢰성을 감소시킬 수 있다. 이상치(Outlier)는 인위적인 장애물(Artificial Obstacle)을 생성할 수 있으며, 과도한 필터링(Excessive Filtering)은 실제 지형 특성(Genuine Terrain Feature)을 제거할 수 있다. 품질 관리(Quality Control)에서는 잡음 감소(Noise Reduction)와 물리적으로 의미 있는 기하학적 불연속(Geometric Discontinuity)의 보존 사이에서 균형을 유지해야 한다.

고도 불확실성(Elevation Uncertainty)은 경사(Slope), 횡경사(Cross-Slope), 거칠기(Roughness)와 같은 파생 지형 특성(Derived Terrain Characteristic)에 직접적인 영향을 미친다. 가까운 간격의 고도 샘플(Elevation Sample)에서 구배(Gradient)를 계산하면 작은 높이 오차(Height Error)도 큰 경사 오차(Slope Error)를 발생시킬 수 있다. 필터링(Filtering)은 무작위 변동(Random Fluctuation)을 감소시킬 수 있지만 급격한 전이(Abrupt Transition)도 약화시킬 수 있다. 따라서 파생량(Derived Quantity)에는 원시 측정값(Original Measurement)과 수치 처리 방법(Numerical Processing Method)을 반영한 불확실성 추정값(Uncertainty Estimate)이 포함되어야 한다.

표면 재구성(Surface Reconstruction)은 원시 센서 측정값(Raw Sensor Measurement)에 존재하는 오차 외에도 모델링 불확실성(Modeling Uncertainty)을 발생시킨다. 평면 적합(Plane Fitting), 보간(Interpolation), 메시 생성(Meshing), 격자 집계(Grid Aggregation)는 국부 지형 연속성(Local Terrain Continuity)에 대한 가정을 적용한다. 이러한 가정은 수직 표면(Vertical Surface), 도랑(Trench), 돌출 구조물(Overhang), 불규칙한 잔해(Irregular Rubble) 주변에서 적절하지 않을 수 있다. 재구성 알고리즘(Reconstruction Algorithm)은 불확실성을 보존하고 충분한 관측값이 없는 영역에 인위적인 지지 표면(Artificial Supporting Surface)을 생성하지 않아야 한다.

기계적 지형 측정(Mechanical Terrain Measurement)에도 접촉 조건(Contact Condition)과 재료 변동성(Material Variability)에 따른 불확실성이 존재한다. 마찰계수(Friction Coefficient), 토양 전단강도(Soil Shear Strength), 관입 저항(Penetration Resistance)은 수분(Moisture), 온도(Temperature), 수직응력(Normal Stress), 시험 절차(Testing Procedure)에 따라 변화할 수 있다. 작은 시편(Small Specimen)에서 얻은 측정값이 주변 지형(Surrounding Terrain)을 대표하지 않을 수 있다. 시험 기록(Test Record)에는 각 기계적 특성(Mechanical Property)과 관련된 물리적 조건(Physical Condition) 및 샘플링 위치(Sampling Location)를 보존해야 한다.

반복성(Repeatability)과 재현성(Reproducibility)은 측정 품질(Measurement Quality)을 나타내는 상호 보완적인 지표이다. 반복성은 엄격하게 통제된 조건(Closely Controlled Condition)에서 수집한 측정값 사이의 일치 정도(Agreement)를 설명하며, 재현성은 관련 조건이 변경되었을 때 발생하는 변동을 고려한다. 작업자(Operator), 계측기(Instrument), 위치(Location), 시험 시기(Testing Session)에 따른 차이는 숨겨진 불확실성 원인(Hidden Source of Uncertainty)을 드러낼 수 있다. 지형 측정 절차(Terrain Measurement Procedure)를 확립할 때는 두 특성을 모두 평가해야 한다.

정확도(Accuracy), 정밀도(Precision), 완전성(Completeness), 일관성(Consistency), 추적성(Traceability)은 지형 데이터 품질(Terrain Data Quality)을 구성하는 서로 다른 차원이다. 정확한 측정값은 적절한 기준값(Reference Value)과 일치하며, 정밀한 측정값은 제한된 변동(Limited Variation)을 나타낸다. 완전한 데이터셋(Complete Dataset)은 필요한 지형 영역과 변수(Variable)를 포함한다. 일관성은 호환 가능한 정의(Compatible Definition)와 좌표계(Coordinate System)를 요구하며, 추적성은 결과를 계측기, 절차, 보정 기록, 처리 이력(Processing History)과 연결한다.

불확실성 전파(Uncertainty Propagation)는 측정량(Measured Quantity)을 결합하여 파생 공학 지표(Derived Engineering Indicator)를 계산할 때 필요하다. 예를 들어 장애물 높이(Obstacle Height)는 두 고도 측정값(Elevation Measurement)에 의존할 수 있으며, 경사(Slope)는 고도 차이(Elevation Difference)와 수평 거리(Horizontal Separation)에 의존한다. 상관된 측정 오차(Correlated Measurement Error)는 단순 평균(Simple Averaging)을 통해 상쇄되지 않을 수 있으므로 고려해야 한다. 해석적 전파(Analytical Propagation), 수치 시뮬레이션(Numerical Simulation), 반복 샘플링(Repeated Sampling)을 통해 결과적인 불확실성을 추정할 수 있다.

신뢰구간(Confidence Interval)과 불확실성 경계(Uncertainty Bound)는 지형 추정값(Terrain Estimate)의 신뢰성을 전달하는 데 도움이 된다. 이러한 값의 해석은 사용된 통계적 가정(Statistical Assumption)과 추정 방법(Estimation Method)에 따라 달라진다. 불확실성 범위(Uncertainty Range)가 없는 공칭 장애물 높이(Nominal Obstacle Height)는 해당 장애물이 차량 지상고 한계(Vehicle Clearance Limit)에 얼마나 근접하는지를 감출 수 있다. 공학 보고서(Engineering Report)에서는 측정값(Measured Value), 추정 불확실성(Estimated Uncertainty), 신뢰도 진술(Confidence Statement), 보수적 설계 여유(Conservative Design Margin)를 구분해야 한다.

환경 조건(Environmental Condition)과 물리적 표면(Physical Surface)이 변화하기 때문에 지형 데이터 품질(Terrain Data Quality)은 시간이 지나면서 저하될 수 있다. 강우(Rainfall), 침식(Erosion), 건설 활동(Construction Activity), 차량 통행(Vehicle Traffic), 토양 변형(Soil Deformation)은 이전에 수집한 측정값을 무효화할 수 있다. 시간 메타데이터(Temporal Metadata)와 주기적인 재평가(Periodic Reassessment)는 저장된 지형 정보(Stored Terrain Information)가 여전히 대표성을 유지하는지 판단하는 데 도움이 된다. 정적 지도(Static Map)를 변화하는 실외 환경(Dynamic Outdoor Environment)에 대한 영구적으로 신뢰할 수 있는 설명으로 취급해서는 안 된다.

품질 보증 절차(Quality Assurance Procedure)에는 보정 점검(Calibration Check), 기준 측정(Reference Measurement), 자동 이상 탐지(Automated Anomaly Detection), 누락 데이터(Missing Data)에 대한 체계적인 검토(Systematic Review)가 포함되어야 한다. 알려진 기하학적 표적(Known Geometric Target)은 고도 정확도(Elevation Accuracy)와 장애물 치수(Obstacle Dimension)의 검증을 지원할 수 있다. 독립적인 측량(Independent Survey)은 정합 드리프트(Registration Drift)나 체계적인 재구성 오차(Systematic Reconstruction Error)를 드러낼 수 있다. 합격 기준(Acceptance Criteria)은 의도된 로봇 이동 의사결정(Robotic Mobility Decision)에 필요한 정확도와 연계되어야 한다.

지형 데이터셋(Terrain Dataset)은 원시 관측값(Raw Observation), 처리된 표현(Processed Representation), 센서 메타데이터(Sensor Metadata), 좌표 기준(Coordinate Reference), 타임스탬프(Timestamp), 보정 정보(Calibration Information), 불확실성 추정값(Uncertainty Estimate)을 보존해야 한다. 재현성(Reproducibility)을 지원하기 위해 처리 매개변수(Processing Parameter)와 소프트웨어 버전(Software Version)도 기록해야 한다. 측정값(Measured Value), 보간값(Interpolated Value), 추론값(Inferred Value)을 구분하면 데이터 변환(Data Transformation) 과정에서 불확실성이 감춰지는 것을 방지할 수 있다. 구조화된 문서화(Structured Documentation)는 서로 다른 센싱 시스템(Sensing System)과 현장 측정 활동(Field Campaign) 사이의 의미 있는 비교를 가능하게 한다.

불확실성을 고려한 통과 가능성 평가(Uncertainty-Aware Traversability Assessment)는 합리적으로 예상할 수 있는 측정 변동(Plausible Measurement Variation)을 고려하더라도 지형이 허용 가능한 상태를 유지하는지를 평가한다. 차량 운용 한계(Operational Limit)에 가까운 경사나 장애물은 추가 센싱(Additional Sensing), 속도 감소(Reduced Speed), 경로 회피(Route Avoidance)를 필요로 할 수 있다. 이러한 결정에는 잘못된 분류(Incorrect Classification)의 결과를 반영해야 한다. 불확실성이 지면 지지(Ground Support), 전복 안전 여유(Rollover Margin), 정지 능력(Stopping Capability)에 영향을 미치는 경우 보수적인 운용(Conservative Operation)이 특히 중요하다.

검증(Validation)에서는 대표적인 운용 조건(Representative Operating Condition)에서 지형 기반 예측(Terrain-Based Prediction)과 관측된 차량 거동(Observed Vehicle Behavior)을 비교해야 한다. 바퀴 미끄럼(Wheel Slip), 차체 자세(Chassis Attitude), 지상고(Ground Clearance), 통과 성공 여부(Traversal Success)의 측정값은 기하학적 및 기계적 지형 추정값(Geometric and Mechanical Terrain Estimate)이 충분히 신뢰할 수 있는지를 보여줄 수 있다. 예측과 관측 사이의 차이(Discrepancy)를 자동으로 차량 동역학(Vehicle Dynamics)의 문제로 돌리지 말고 원인을 조사해야 한다. 반복 검증(Repeated Validation)은 센싱 모델(Sensing Model)과 운용 임계값(Operational Threshold)의 개선을 지원한다.

지형 측정 불확실성(Terrain Measurement Uncertainty)과 데이터 품질(Data Quality)은 신뢰할 수 있는 이동 성능 공학(Trustworthy Mobility Engineering)의 기반을 형성한다. 신뢰할 수 있는 의사결정(Reliable Decision)을 위해서는 정확한 센싱(Accurate Sensing), 보정된 좌표 변환(Calibrated Transformation), 충분한 공간적 관측 범위(Adequate Spatial Coverage), 투명한 데이터 처리(Transparent Processing), 명시적인 불확실성 표현(Explicit Uncertainty Representation)이 필요하다. 이러한 관행은 지형 관측값(Terrain Observation)을 타당한 공학적 결론(Defensible Engineering Conclusion)과 연결한다. 추적 가능한 근거(Traceable Evidence)와 검증된 신뢰 한계(Validated Confidence Limit)를 유지하면 자율이동로봇은 복잡한 환경에서 더 높은 예측 가능성(Predictability)을 바탕으로 운용될 수 있다.
