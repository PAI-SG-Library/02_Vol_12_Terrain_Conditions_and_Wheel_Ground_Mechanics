**Volume 12. Terrain Conditions and Wheel Ground Mechanics**

# 05. Wheel Diameter and Geometric Design

## 05.01 Wheel Diameter Radius and Geometric Scaling

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 장애물 극복(Obstacle Negotiation), 지상고(Ground Clearance), 회전 속도(Rotational Speed), 휠-지면 상호작용(Wheel-Ground Interaction)에 직접적인 영향을 미치기 때문에 자율이동로봇(Autonomous Mobile Robot, AMR) 설계에서 기본적인 기하학적 매개변수(Geometric Parameter)이다. 공칭 직경(Nominal Diameter)은 하중이 가해지지 않은 휠의 양 끝 사이 거리를 의미하며, 공칭 반경(Nominal Radius)은 그 절반이다. 이러한 치수는 다양한 지형 조건(Terrain Conditions)에서 이동 성능(Mobility Performance)을 평가하기 위한 초기 기하학적 기준을 설정한다.

유효 구름 반경(Effective Rolling Radius)은 실제 휠이 수직 하중(Vertical Load), 공기압(Inflation Pressure), 지면 접촉 조건(Ground Contact Conditions)에 따라 변형되기 때문에 공칭 반경(Nominal Radius)과 차이가 발생한다. 단단한 표면(Hard Surface)에서 작동하는 강체 휠(Rigid Wheel)은 이러한 차이가 상대적으로 작을 수 있다. 반면 공기압 타이어(Pneumatic Tire)와 유연한 휠(Compliant Wheel)은 더 큰 변형을 경험하며, 운행 중 휠 회전량과 실제 차량 이동 거리 사이의 관계에 변화를 발생시킨다.

이동성 공학(Mobility Engineering)에서는 공칭 반경(Nominal Radius), 하중 반경(Loaded Radius), 유효 구름 반경(Effective Rolling Radius)의 세 가지 반경 정의가 특히 중요하다. 공칭 반경은 제조된 휠의 기하학적 형상을 나타내며, 하중 반경은 휠 중심에서 지지 표면까지의 수직 거리를 의미한다. 유효 구름 반경은 특정 구름 조건(Rolling Conditions)에서 각속도(Angular Velocity)와 전진 속도(Forward Velocity)의 관계를 나타내며, 기하학적으로 측정한 반경과 구별해야 한다.

종방향 미끄러짐(Longitudinal Slip)이 없는 이상적인 구름 운동(Ideal Rolling)에서는 차량 속도(Vehicle Speed)를 휠 각속도(Wheel Angular Velocity)와 유효 구름 반경(Effective Rolling Radius)의 곱으로 표현할 수 있다. 이러한 관계는 휠 오도메트리(Wheel Odometry), 구동계 용량 산정(Drivetrain Sizing), 속도 제어(Velocity Control)의 기하학적 기초를 형성한다. 타이어 변형(Tire Deformation), 공기압 변화(Pressure Variation), 하중(Loading)에 의해 구름 반경이 달라지면 동일한 각속도에서도 실제 차량 속도가 달라질 수 있다.

휠 원주(Wheel Circumference)는 또 다른 중요한 기하학적 관계를 제공한다. 완전한 강체 원형 휠(Perfectly Rigid Circular Wheel)의 원주는 원주율(Pi)과 직경(Diameter)의 곱이며, 이상적인 구름 조건에서 휠이 한 바퀴 회전하면 원주 길이만큼 선형 변위(Linear Displacement)가 발생한다. 실제 이동로봇(Mobile Robot)에서는 신뢰할 수 있는 이동 거리 추정(Distance Estimation)을 유지하기 위해 유효 구름 반경(Effective Rolling Radius), 종방향 미끄러짐(Longitudinal Slip), 표면 변형(Surface Deformation)을 고려하여 이러한 관계를 보정해야 한다.

기하학적 스케일링(Geometric Scaling)은 휠 치수가 차량 이동 중 마주치는 지형 특징(Terrain Features)의 상대적인 크기에 어떤 영향을 미치는지 설명한다. 높이가 50밀리미터인 단차(Step)는 직경 200밀리미터 휠과 직경 500밀리미터 휠에 서로 다른 기하학적 난이도를 제공한다. 따라서 장애물 높이(Obstacle Height)는 절대적인 측정값만으로 해석하기보다 휠 반경(Wheel Radius) 또는 직경(Wheel Diameter)에 대한 상대적인 비율로 평가해야 한다.

무차원 장애물 높이 비율(Dimensionless Obstacle-Height Ratio)은 일반적으로 장애물 높이를 휠 반경으로 나눈 값으로 표현한다. 이 비율을 이용하면 서로 다른 휠 크기에서 기하학적으로 유사한 장애물 상호작용(Obstacle Interaction)을 비교할 수 있다. 비율이 작을수록 강체 단차(Rigid Step)를 극복하기 위한 접촉 기하학(Contact Geometry)이 일반적으로 유리하지만, 실제 통과 성공 여부는 접지력(Traction), 가용 토크(Available Torque), 차량 구성(Vehicle Configuration), 하중 분포(Load Distribution)에 의해서도 결정된다.

휠 직경(Wheel Diameter)은 이상적인 강체 접촉 조건(Ideal Rigid-Contact Conditions)에서 지면에 대한 휠 중심(Wheel Center)의 위치도 결정한다. 다른 기하학적 조건이 동일하다면 직경이 증가할수록 차축 중심(Axle Center)의 높이가 증가한다. 그러나 실제 차량의 지상고(Ground Clearance)는 섀시 형상(Chassis Geometry), 서스펜션 장착 구조(Suspension Mounting), 타이어 변형(Tire Deformation), 부품 배치(Component Packaging)에 따라 달라지므로 차축 높이와 차체 하부 최소 지상고(Minimum Underbody Clearance)가 반드시 일치하는 것은 아니다.

휠 직경(Wheel Diameter)과 지형 파장(Terrain Wavelength)의 관계는 표면 불규칙성(Surface Irregularities)을 평가할 때 중요하다. 작은 휠(Small Wheel)은 반경에 비해 짧은 기하학적 요철(Geometric Disturbance)에 더 민감하게 반응하는 반면, 큰 휠(Large Wheel)은 동일한 지형 특징을 상대적으로 완만한 접촉 기하학 변화(Contact Geometry Variation)로 통과할 수 있다. 이러한 차이는 섀시(Chassis)에 전달되는 가진(Excitation)에 영향을 미치지만, 실제 진동(Vibration)은 주행 속도(Speed)와 서스펜션 동역학(Suspension Dynamics)에 의해서도 달라진다.

휠 직경(Wheel Diameter)은 로봇이 수직 장애물(Vertical Obstacle)을 만날 때 접근 기하학(Approach Geometry)에 영향을 미친다. 반경이 커지면 장애물 접촉점(Obstacle Contact Point)과 휠 중심(Wheel Center)의 상대적 위치가 달라져 상향 이동을 시작하는 기하학적 난이도가 감소할 수 있다. 그러나 접촉력 방향(Contact Force Direction), 가용 마찰력(Available Friction), 구동 토크(Drive Torque), 다른 지지 휠의 반력(Supporting Wheel Reactions)도 함께 고려해야 하므로 휠 직경만으로 등판 능력(Climbing Capability)을 결정할 수는 없다.

휠 반경(Wheel Radius)과 구동 토크(Drive Torque)의 관계는 회전 역학(Rotational Mechanics)에서 직접 도출된다. 휠 원주에서 일정한 접선력(Tangential Force)을 발생시키려면 필요한 차축 토크(Axle Torque)는 유효 반경(Effective Radius)에 비례하여 증가한다. 따라서 큰 휠(Large Wheel)은 작은 휠(Small Wheel)보다 장애물과의 기하학적 상호작용에서 유리할 수 있지만, 동일한 접선력을 생성해야 하는 경우 더 높은 토크가 요구된다.

휠 직경(Wheel Diameter)은 목표 차량 속도(Target Vehicle Velocity)를 달성하는 데 필요한 회전 속도(Rotational Speed)에도 영향을 미친다. 이상적인 구름 조건에서 각속도(Angular Velocity)는 유효 구름 반경(Effective Rolling Radius)이 증가할수록 감소한다. 따라서 큰 휠은 동일한 선속도(Linear Speed)를 더 낮은 회전 속도로 달성할 수 있으며, 작은 휠은 더 많은 회전이 필요하다. 이러한 관계는 감속기 기어비(Gearbox Ratio), 모터 운전점(Motor Operating Point), 엔코더 분해능(Encoder Resolution), 구동계 선정(Drivetrain Selection)에 영향을 미친다.

기하학적 상사성(Geometric Similarity)은 서로 다른 크기의 휠과 이동 플랫폼(Mobile Platform)을 체계적으로 비교하는 방법을 제공한다. 모든 선형 치수(Linear Dimensions)에 동일한 스케일 계수(Scale Factor)를 적용하면 면적(Area)은 해당 계수의 제곱에 비례하고 체적(Volume)은 세제곱에 비례하여 증가한다. 따라서 질량(Mass), 구조 강도(Structural Strength), 접촉 조건(Contact Conditions)을 고려하지 않고 휠 직경만 확대하는 것으로는 이동로봇의 전체 기계적 거동(Mechanical Behavior)을 동일하게 유지할 수 없다.

제곱-세제곱 법칙(Square-Cube Law)은 시제품(Prototype)을 고하중 실외 플랫폼(Heavy-Duty Outdoor Platform)으로 확대할 때 특히 중요하다. 재료 밀도(Material Density)와 전체 형상 비율(Overall Proportions)이 일정하게 유지되면 기하학적 치수 증가에 따라 차량 질량(Vehicle Mass)이 크게 증가할 수 있다. 반면 지지 면적(Supporting Area)과 구조 단면적(Structural Cross Section)은 체적과 다른 비율로 증가한다. 따라서 엔지니어는 기하학적 상사성에만 의존하지 않고 휠 하중(Wheel Loading), 구조 응력(Structural Stress), 지지력(Bearing Capacity), 구동계 요구사항(Drivetrain Requirements)을 다시 평가해야 한다.

휠 직경(Wheel Diameter)과 휠 폭(Wheel Width)은 서로 독립적이면서도 상호작용하는 기하학적 변수(Geometric Variables)로 취급해야 한다. 직경은 주로 구름 기하학(Rolling Geometry), 차축 높이(Axle Height), 장애물 접촉 관계(Obstacle-Contact Relationships)를 결정하며, 폭은 잠재적인 접촉 영역(Contact Region)과 하중 분포(Load Distribution)에 영향을 미친다. 변형 가능한 지형(Deformable Terrain)에서는 직경, 폭, 타이어 유연성(Tire Compliance), 수직 하중(Normal Load)의 복합적인 영향이 접촉 기하학과 토양 변형(Soil Deformation)을 결정한다.

변형 가능한 지형(Deformable Terrain)에서는 휠-지면 접촉 영역(Wheel-Ground Contact Region)을 하나의 고정된 기하학적 반경(Fixed Geometric Radius)만으로 적절하게 표현할 수 없다. 휠 침하(Wheel Sinkage)는 차축과 지형 표면(Terrain Surface)의 상대적 위치를 변화시키며, 토양 변형(Soil Deformation)은 접촉 진입 영역(Contact Entry Region)과 이탈 영역(Contact Exit Region)을 변경한다. 큰 휠은 일부 기하학적 지형 저항(Terrain Resistance)을 감소시킬 수 있지만, 실제 성능은 토양 특성(Soil Properties), 하중 조건(Loading), 휠 구조(Wheel Construction)에 따라 달라진다.

휠 반경(Wheel Radius)은 무차원 이동성 매개변수(Dimensionless Mobility Parameters)를 정의하기 위한 유용한 기준이기도 하다. 장애물 높이(Obstacle Height), 침하 깊이(Sinkage Depth), 표면 거칠기 진폭(Surface Roughness Amplitude), 지형 특징 간격(Terrain-Feature Spacing)을 반경으로 정규화(Normalization)하면 서로 다른 휠 크기 사이의 비교가 가능하다. 이러한 비율은 기하학적 영향(Geometric Effects)을 절대 치수(Absolute Dimensions)와 구별하는 데 도움이 되며, 이동성 모델(Mobility Models), 시뮬레이션 연구(Simulation Studies), 실험적 성능 분류(Experimental Performance Classification)에 일관된 입력값을 제공한다.

실용적인 기하학적 설계 프로세스(Geometric Design Process)는 예상 장애물 치수(Expected Obstacle Dimensions), 표면 불규칙성(Surface Irregularities), 최소 지상고 요구사항(Minimum Clearance Requirements)을 포함하는 지형 운용 범위(Terrain Envelope)를 정의하는 것에서 시작한다. 이후 엔지니어는 후보 휠 직경(Candidate Wheel Diameters)을 선정하고 이러한 제약조건과의 관계를 계산한다. 초기 선정 결과는 구동계 성능(Drivetrain Capability), 구조적 배치(Structural Packaging), 안정성(Stability), 휠-지면 접촉 거동(Wheel-Ground Contact Behavior)을 통합적으로 평가할 때까지 잠정적인 설계안으로 유지해야 한다.

제조 치수(Manufacturing Dimensions)와 실제 운용 치수(Operational Dimensions)도 공학적 검증(Engineering Validation) 과정에서 구분해야 한다. 타이어 공차(Tire Tolerances), 트레드 마모(Tread Wear), 공기압(Inflation Pressure), 온도(Temperature), 적재하중 변화(Payload Variations)는 유효 구름 기하학(Effective Rolling Geometry)을 변화시킬 수 있다. 따라서 공칭 직경(Nominal Diameter)과 함께 측정된 하중 반경(Loaded Radius), 유효 구름 반경(Effective Rolling Radius)을 기록하고, 반복 가능한 성능 평가(Repeatable Performance Assessment)를 지원하도록 해당 운용 조건(Operating Conditions)을 문서화해야 한다.

휠 직경 선정(Wheel Diameter Selection)은 궁극적으로 독립적인 부품 결정이 아니라 시스템 수준의 기하학적 절충(System-Level Geometric Compromise)을 의미한다. 직경을 증가시키면 장애물 접촉 기하학(Obstacle-Contact Geometry)이 개선되고 회전 속도 요구사항(Rotational Speed Requirements)이 감소할 수 있지만, 부품 배치 공간(Packaging Demands), 휠 질량(Wheel Mass), 회전 관성(Rotational Inertia), 토크 요구사항(Torque Requirements)이 증가할 수도 있다. 따라서 신뢰할 수 있는 선정 과정에는 지형 기하학(Terrain Geometry), 휠 구조(Wheel Construction), 차량 아키텍처(Vehicle Architecture), 목표 운용 조건(Intended Operating Conditions)에 대한 통합적인 평가가 필요하다.

일관된 공학적 프레임워크(Engineering Framework)는 기하학적 실현 가능성(Geometric Feasibility)과 실증된 이동 성능(Demonstrated Mobility Performance)을 명확히 구분해야 한다. 휠 반경(Wheel Radius)은 중요한 치수 관계(Dimensional Relationships)를 설정하지만, 실제 지형 통과 성공 여부는 기하학(Geometry), 접지력(Traction), 토크(Torque), 구조 하중(Structural Loading), 환경 조건(Environmental Conditions)의 상호작용에 따라 결정된다. 이러한 구분은 이후 작은 휠과 큰 휠의 비교, 장애물 등판(Obstacle Climbing), 충격 응답(Impact Response), 구름 저항(Rolling Resistance), 휠 직경 최적화(Wheel Diameter Optimization)를 분석하기 위한 기초를 제공한다.

## 05.02 Small vs Large Wheel Mobility Characteristics

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 다양한 지형 조건(Terrain Conditions)에서 운용되는 자율이동로봇(Autonomous Mobile Robot, AMR)의 이동 특성(Mobility Characteristics)에 상당한 영향을 미친다. 작은 휠(Small Wheel)과 큰 휠(Large Wheel)은 장애물 극복(Obstacle Negotiation), 구름 저항(Rolling Resistance), 접지력(Traction), 차량 구성 요소 배치(Vehicle Packaging), 구동계 성능(Drivetrain Performance)에서 서로 다른 특성을 나타낸다. 이러한 차이를 이해하는 것은 이동 능력(Mobility Capability), 기계적 효율(Mechanical Efficiency), 시스템 수준의 설계 제약조건(System-Level Design Constraints) 사이에서 균형을 이루는 휠 치수를 선정하는 데 필수적이다.

작은 휠(Small Wheel)은 일반적으로 매끄러운 실내 표면(Smooth Indoor Surface)에서 운용되는 소형 이동로봇(Compact Mobile Robot)에 유리하다. 작은 치수는 낮은 차체 구조(Low-Profile Chassis Design), 소형 구동 모듈(Compact Drive Module), 제한된 공간 내 효율적인 부품 배치(Efficient Packaging)를 지원한다. 창고(Warehouse), 병원(Hospital), 산업 시설(Industrial Facility)에서는 바닥 조건이 예측 가능하고 장애물 높이가 운용 요구사항에 따라 제한되는 경우 작은 휠을 선호하는 경향이 있다.

큰 휠(Large Wheel)은 이동로봇이 불규칙한 실외 지형(Uneven Outdoor Terrain), 자갈(Gravel), 손상된 포장도로(Damaged Pavement), 개별 장애물(Isolated Obstacle)을 통과해야 하는 경우 특히 유리하다. 증가한 반경(Radius)은 휠 중심(Wheel Center)과 높은 위치의 접촉점(Elevated Contact Point) 사이의 기하학적 관계(Geometric Relationship)를 개선한다. 일반적으로 표면 불규칙성(Surface Irregularities)의 상대적인 심각도를 감소시키며, 작은 휠보다 유리한 접촉 기하학(Contact Geometry)으로 장애물에 접근할 수 있도록 한다.

상대 장애물 높이(Relative Obstacle Height)는 휠 크기를 비교하는 유용한 기준을 제공한다. 높이 50밀리미터의 장애물(Obstacle)은 직경 400밀리미터 휠의 반경에 대해서는 4분의 1에 해당하지만, 직경 200밀리미터 휠의 반경에 대해서는 절반에 해당한다. 두 휠이 동일한 물리적 장애물(Physical Obstacle)을 만나더라도 작은 휠은 더 까다로운 기하학적 조건(Geometric Condition)에 놓이게 되며, 이로 인해 장애물 등판 난이도(Climbing Difficulty)가 증가할 수 있다.

작은 휠(Small Wheel)은 단차(Step), 이음부(Joint), 포트홀 가장자리(Pothole Edge)를 통과할 때 접촉 기하학(Contact Geometry)의 급격한 변화를 경험하는 경향이 있다. 이러한 전환은 특히 높은 통과 속도(Traversal Speed)에서 휠 중심 운동(Wheel-Center Motion)과 접촉력(Contact Force)의 빠른 변화를 발생시킬 수 있다. 큰 휠은 일반적으로 동일한 장애물을 더 완만한 기하학적 변화로 통과하지만, 실제 충격 하중(Impact Load)은 타이어 유연성(Tire Compliance), 서스펜션 특성(Suspension Characteristics), 차량 동역학(Vehicle Dynamics)에 따라 달라진다.

구름 저항(Rolling Resistance)은 작은 휠과 큰 휠 사이의 또 다른 중요한 차이이다. 변형 가능한 표면(Deformable Surface)에서는 큰 직경이 휠-토양 접촉 기하학(Wheel-Soil Contact Geometry)을 변화시켜 특정 지형 변형 효과(Terrain Deformation Effects)의 심각도를 감소시킬 수 있다. 그러나 구름 저항은 타이어 구조(Tire Construction), 공기압(Inflation Pressure), 수직 하중(Normal Load), 토양 특성(Soil Properties)에도 영향을 받는다. 따라서 직경을 증가시키는 것이 모든 운용 조건에서 구름 저항 감소를 보장하지는 않는다.

매끄러운 강체 바닥(Smooth Rigid Floor)에서는 적절한 재료(Materials), 베어링(Bearings), 접촉 조건(Contact Conditions)이 유지된다면 작은 휠도 만족스러운 구름 효율(Rolling Efficiency)을 제공할 수 있다. 소형 구조(Compact Construction)는 부품 질량(Component Mass)을 감소시키고 기계적 통합(Mechanical Integration)을 단순화할 수 있다. 그러나 지나치게 작은 휠은 바닥 이음부(Floor Joint), 이물질(Debris), 국부적인 표면 결함(Localized Surface Defect)에 민감해져 진동(Vibration), 접촉 교란(Contact Disturbance), 유지보수 요구사항(Maintenance Requirements)이 증가할 수 있다.

휠 직경(Wheel Diameter)은 일정한 차량 속도(Vehicle Velocity)를 유지하는 데 필요한 회전 속도(Rotational Speed)에 영향을 미친다. 이상적인 구름 조건(Ideal Rolling Conditions)에서 동일한 전진 속도(Forward Speed)를 유지하려면 작은 휠이 큰 휠보다 빠르게 회전해야 한다. 이는 모터 속도 선정(Motor Speed Selection), 감속기 설계(Gearbox Design), 베어링 운전 조건(Bearing Operating Conditions), 엔코더 측정(Encoder Measurements)에 영향을 미친다. 큰 휠은 필요한 회전 속도를 낮추지만, 토크(Torque)와 부품 배치(Packaging)에 관한 다른 요구사항을 발생시킨다.

일정한 접선 구동력(Tangential Driving Force)을 발생시키기 위해 필요한 휠 토크(Wheel Torque)는 유효 구름 반경(Effective Rolling Radius)에 비례하여 증가한다. 따라서 동일한 접선력을 생성하려면 큰 휠이 작은 휠보다 더 높은 차축 토크(Axle Torque)를 필요로 한다. 이러한 관계는 서로 다른 휠 직경에 대한 구동계 아키텍처(Drivetrain Architecture)를 비교할 때 모터 효율(Motor Efficiency), 감속비(Gear Reduction), 접지력 한계(Traction Limits), 가용 전력(Available Electrical Power)과 함께 고려해야 한다.

작은 휠(Small Wheel)은 소형 액추에이터(Compact Actuator)와 정밀한 저속 기동(Precise Low-Speed Maneuvering)이 요구되는 응용 분야에서 장점을 제공할 수 있다. 작은 반경은 충분한 접지력(Traction)이 확보된다는 조건에서 동일한 차축 토크(Axle Torque)로 더 큰 이상적인 접선력(Ideal Tangential Force)을 생성할 수 있도록 한다. 그러나 상대적으로 높은 회전 속도와 제한적인 장애물 극복 능력(Obstacle Capability)은 거친 지형(Rough Terrain)이나 고하중 실외 플랫폼(Heavily Loaded Outdoor Platform)에 대한 적용 가능성을 제한할 수 있다.

큰 휠(Large Wheel)은 휠-지면 접촉 영역(Wheel-Ground Contact Region)을 넘어 차량 기하학(Vehicle Geometry)에도 영향을 미친다. 직경을 증가시키면 차축 높이(Axle Height)가 높아지고 섀시 구성(Chassis Configuration)에 따라 지상고(Ground Clearance)가 개선될 수 있다. 동시에 더 큰 휠 외형 공간(Wheel Envelope)은 서스펜션 스트로크(Suspension Travel), 조향 운동(Steering Movement), 보호 구조물(Protective Structures), 구동계 부품(Drivetrain Components)을 위한 추가 공간을 요구하므로 소형 차량 아키텍처(Compact Vehicle Architecture)에서 통합상의 어려움을 발생시킨다.

큰 휠을 선정할 때는 차량 안정성(Vehicle Stability)을 고려해야 한다. 증가한 휠 직경을 수용하기 위해 섀시(Chassis)나 적재물(Payload)의 위치를 높이면 무게중심(Center of Gravity)이 상승하여 경사면(Slope)에서 안정성 여유(Stability Margin)가 감소할 수 있다. 그러나 서스펜션 기하학(Suspension Geometry)과 부품 배치(Component Placement)를 통해 차축 높이 변화를 보상할 수 있으므로 큰 휠이 반드시 높은 무게중심을 발생시키는 것은 아니다. 따라서 안정성은 전체 차량 구성(Complete Vehicle Configuration)을 기준으로 평가해야 한다.

휠 질량(Wheel Mass)과 회전 관성(Rotational Inertia)은 재료 분포(Material Distribution)와 구조(Construction)에 따라 직경 증가와 함께 상당히 커질 수 있다. 증가한 회전 관성은 가속(Acceleration), 제동 응답(Braking Response), 휠 회전 속도를 변화시키는 데 필요한 에너지(Energy)에 영향을 미친다. 경량 휠 구조(Lightweight Wheel Structure)는 이러한 영향을 감소시킬 수 있지만, 구조 강도(Structural Strength), 충격 저항(Impact Resistance), 내구성 요구사항(Durability Requirements)이 달성 가능한 질량 감소를 제한할 수 있다.

작은 휠(Small Wheel)은 구조와 질량 분포(Mass Distribution)가 유사한 경우 일반적으로 더 낮은 휠 회전 관성(Wheel Rotational Inertia)을 제공한다. 이는 휠 각속도(Wheel Angular Velocity)의 빠른 변화와 응답성이 높은 저속 제어(Responsive Low-Speed Control)를 지원할 수 있다. 그러나 차량 가속도(Vehicle Acceleration)는 궁극적으로 전체 질량(Total Mass), 환산 관성(Reflected Inertia), 가용 접지력(Available Traction), 모터 성능(Motor Performance)에 따라 결정되므로 작은 휠이 자동으로 우수한 동적 응답(Dynamic Response)을 보장하지는 않는다.

연약 지형(Soft Terrain)에서는 휠 직경(Wheel Diameter)이 휠 폭(Wheel Width), 하중(Load), 토양 강도(Soil Strength)와 상호작용하여 침하 거동(Sinkage Behavior)을 결정한다. 큰 휠은 더 긴 접촉 영역(Contact Region)에 하중을 분산시키고 다짐 저항(Compaction Resistance)의 일부 성분을 감소시킬 수 있다. 작은 휠은 불리한 하중 조건(Loading Conditions)에서 상대적으로 더 깊은 침하(Relative Sinkage)를 경험할 수 있다. 그러나 실제 반응은 직경만을 기준으로 판단하기보다 지반역학 분석(Terramechanics Analysis)을 통해 평가해야 한다.

접지 성능(Traction Performance)은 휠 크기만으로 결정할 수 없다. 가용 종방향 힘(Available Longitudinal Force)은 휠-지면 접촉면(Wheel-Ground Interface), 수직 하중(Normal Loading), 미끄러짐 조건(Slip Conditions), 지형 특성(Terrain Properties)에 따라 달라진다. 큰 휠은 장애물 접촉(Obstacle Engagement)과 접촉 기하학(Contact Geometry)을 개선할 수 있으며, 작은 휠은 동일한 차축 토크에서 더 높은 이상적인 접선력(Ideal Tangential Force)을 생성할 수 있다. 그러나 충분한 지면 부착력(Ground Adhesion)이 확보되지 않으면 어느 특성도 더 높은 실제 가용 접지력(Usable Traction)을 보장하지 않는다.

휠 직경(Wheel Diameter)은 지형 거칠기(Terrain Roughness)와 차량 진동(Vehicle Vibration)의 상호작용에도 영향을 미친다. 작은 휠은 정규화된 진폭(Normalized Amplitude)이 더 큰 표면 특징(Surface Features)을 만나므로 수직 가진(Vertical Excitation)과 섀시 교란(Chassis Disturbance)이 증가할 수 있다. 큰 휠은 기하학적 불리함(Geometric Severity)을 감소시킬 수 있지만, 민감한 장비(Sensitive Equipment)와 적재물(Payload)에 전달되는 실제 진동은 서스펜션 강성(Suspension Stiffness), 감쇠(Damping), 타이어 유연성(Tire Compliance), 통과 속도(Traversal Speed)에 의해 결정된다.

다륜 로봇(Multiwheel Robot)에서는 휠 직경(Wheel Diameter)을 휠베이스(Wheelbase), 차축 간격(Axle Spacing), 서스펜션 관절 운동(Suspension Articulation)과 함께 평가해야 한다. 상대적으로 작은 휠을 사용하는 6륜 플랫폼(Six-Wheel Platform)은 협조적인 하중 분담(Coordinated Load Sharing)과 지속적인 지면 접촉(Continuous Ground Contact)을 통해 우수한 장애물 극복 능력(Obstacle Capability)을 달성할 수 있다. 반대로 큰 휠을 사용하는 4륜 플랫폼(Four-Wheel Platform)도 불충분한 관절 운동(Insufficient Articulation), 불리한 중량 분포(Unfavorable Weight Distribution), 접지력 상실(Loss of Traction)로 인해 성능이 제한될 수 있다.

휠 직경(Wheel Diameter)은 접촉 역학(Contact Mechanics)과 차량 부품 배치(Vehicle Packaging)를 통해 선회 성능(Turning Performance)에 간접적으로 영향을 미친다. 큰 타이어(Large Tire)는 더 넓은 조향 간섭 방지 공간(Steering Clearance)을 요구할 수 있으며, 접촉 패치 기하학(Contact Patch Geometry)에 따라 추가적인 조향 저항(Steering Resistance)을 발생시킬 수 있다. 작은 휠은 소형 조향 구조(Compact Steering Layout)를 단순화하지만 거친 표면에서는 성능이 저하될 수 있다. 따라서 선회 능력(Turning Capability)은 휠 크기, 조향 아키텍처(Steering Architecture), 타이어 특성(Tire Properties), 지형 조건(Terrain Conditions)에 따라 결정된다.

에너지 효율(Energy Efficiency)은 어느 한 휠 크기가 보편적으로 유리한 것이 아니라 서로 경쟁하는 여러 효과를 포함한다. 큰 휠은 특정 지형 관련 손실(Terrain-Related Losses)을 감소시킬 수 있지만 휠 질량(Wheel Mass)과 구동계 토크 요구사항(Drivetrain Torque Demands)을 증가시킬 수 있다. 작은 휠은 부품 질량(Component Mass)을 감소시킬 수 있지만 더 높은 회전 속도(Rotational Speed)가 필요하고 불규칙한 표면에서 더 큰 저항을 경험할 수 있다. 따라서 전체 에너지 소비(Overall Energy Consumption)는 대표적인 임무 프로파일(Representative Mission Profiles)을 기준으로 평가해야 한다.

휠 직경 선정(Wheel Diameter Selection)은 목표 운용 환경(Intended Operating Environment)과 요구되는 이동 성능 범위(Mobility Envelope)를 정의하는 것에서 시작해야 한다. 실내 로봇(Indoor Robot)은 소형 치수(Compact Dimensions), 낮은 바닥 하중(Low Floor Loading), 기동성(Maneuverability), 예측 가능한 구름 조건(Predictable Rolling Conditions)을 우선할 수 있다. 실외 로봇(Outdoor Robot)은 일반적으로 더 높은 장애물 허용 능력(Obstacle Tolerance), 지형 적응성(Terrain Adaptability), 지상고(Ground Clearance)를 요구한다. 실내외 혼합 환경 플랫폼(Mixed-Environment Platform)은 가장 큰 휠이 반드시 최적이라고 가정하지 않고 이러한 요구사항 사이의 균형을 유지해야 한다.

실용적인 비교(Practical Comparison)는 동일한 차량 질량(Vehicle Mass), 적재하중(Payload), 지형(Terrain), 속도(Speed) 조건에서 후보 휠(Candidate Wheels)을 평가해야 한다. 중요한 측정 항목에는 장애물 통과 성공률(Obstacle Traversal Success), 휠 미끄러짐(Wheel Slip), 침하(Sinkage), 구름 저항(Rolling Resistance), 진동(Vibration), 모터 토크(Motor Torque), 에너지 소비(Energy Consumption), 열적 거동(Thermal Behavior)이 포함된다. 통제된 실험(Controlled Experiments)과 검증된 시뮬레이션 모델(Validated Simulation Models)은 단순화된 기하학적 비교만으로 충분히 예측하기 어려운 설계 절충관계(Design Tradeoffs)를 밝혀낼 수 있다.

작은 휠(Small Wheel)과 큰 휠(Large Wheel)의 구분은 궁극적으로 보편적인 직경 기준(Universal Diameter Threshold)에 의해 정의되는 것이 아니라 차량과 지형에 대한 상대적인 개념이다. 실내 서비스 로봇(Indoor Service Robot)에서 큰 휠로 간주되는 휠도 고하중 실외 플랫폼(Heavy-Duty Outdoor Platform)에서는 상대적으로 작은 휠일 수 있다. 따라서 공학적 의사결정(Engineering Decisions)은 정규화된 지형 치수(Normalized Terrain Dimensions), 차량 하중(Vehicle Loading), 측정 가능한 성능 요구사항(Measurable Performance Requirements)을 활용하여 의미 있는 비교 기준을 설정해야 한다.

효과적인 이동성 설계(Mobility Design)는 휠 직경(Wheel Diameter)을 타이어 폭(Tire Width), 타이어 구조(Tire Construction), 서스펜션(Suspension), 구동계(Drivetrain), 섀시 기하학(Chassis Geometry)과 통합적으로 고려한다. 작은 휠은 통제된 표면(Controlled Surface)에서 소형화(Compactness)와 잠재적인 기계적 장점(Mechanical Advantages)을 제공하며, 큰 휠은 일반적으로 거친 지형(Rough Terrain)과 장애물 극복(Obstacle Negotiation)에 더 유리한 기하학적 조건을 제공한다. 최적의 해결책(Optimal Solution)은 검증된 임무 요구사항(Validated Mission Requirements)과 운용 제약조건(Operational Constraints)을 기준으로 이러한 특성 사이의 균형을 확보하는 과정에서 도출된다.

## 05.03 Wheel Diameter and Obstacle Contact Geometry

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 이동로봇(Mobile Robot)이 장애물(Obstacle)과 접촉하고 수평 구름 운동(Horizontal Rolling)에서 상향 운동(Upward Motion)으로 전환하는 방식을 결정하는 데 기본적인 역할을 한다. 장애물 접촉 기하학(Obstacle Contact Geometry)은 휠 중심(Wheel Center), 장애물 표면(Obstacle Surface), 접촉점(Contact Point), 지면 평면(Ground Plane) 사이의 공간적 관계(Spatial Relationship)를 설명한다. 이러한 관계는 접촉력(Contact Force)의 방향을 결정하고 성공적인 장애물 극복(Obstacle Negotiation)에 필요한 기하학적 조건(Geometric Conditions)을 설정한다.

강체 원형 휠(Rigid Circular Wheel)이 수직 단차(Vertical Step)에 접근할 때 초기 장애물 접촉점(Initial Obstacle Contact Point)은 휠 반경(Wheel Radius)과 단차 높이(Step Height)에 따라 달라진다. 단차가 휠 중심보다 낮으면 휠은 등판(Climbing)을 시작하기 전에 장애물의 상단 모서리(Upper Corner)와 접촉할 수 있다. 휠 중심에 대한 이 모서리의 위치는 접촉 반력(Contact Reaction)의 모멘트 암(Moment Arm)을 결정하며, 상향 회전(Upward Rotation)을 시작하는 데 필요한 기계적 작용(Mechanical Effort)에 영향을 미친다.

장애물 높이(Obstacle Height)와 휠 반경(Wheel Radius)의 비율은 기하학적 난이도(Geometric Difficulty)를 나타내는 무차원 척도(Dimensionless Measure)를 제공한다. 비율이 작을수록 일반적으로 더 유리한 장애물 접촉 구성(Obstacle Contact Configuration)에 해당하며, 비율이 클수록 기하학적 난이도가 증가한다. 이러한 관계를 활용하면 절대적인 장애물 치수(Absolute Obstacle Dimensions)에만 의존하지 않고 동일한 지형 특징(Terrain Features)에 대해 서로 다른 휠 직경을 비교할 수 있다.

반경이 R인 휠(Wheel)이 높이 h의 수직 단차(Vertical Step)에 접근하고 h가 R보다 작은 경우를 고려할 수 있다. 휠이 하부 지면(Lower Ground)의 지지를 유지하면서 상단 모서리(Upper Corner)에 접촉하는 순간, 휠 중심과 장애물 모서리 사이의 수직 거리(Vertical Separation)는 R에서 h를 뺀 값이다. 수평 거리(Horizontal Separation)는 원의 기하학(Circular Geometry)으로부터 도출되며, 2Rh에서 h의 제곱을 뺀 값의 제곱근과 같다.

이러한 수평 거리(Horizontal Separation)는 초기 등판 조건(Initial Climbing Condition)을 평가하기 위한 중요한 기하학적 모멘트 암(Geometric Lever Arm)을 나타낸다. 장애물 높이(Obstacle Height)가 휠 반경(Wheel Radius)에 가까워질수록 수평 거리는 감소하고 접촉 모서리(Contact Corner)는 휠 중심 높이(Wheel-Center Elevation)에 가까워진다. 그 결과 힘과 모멘트의 관계(Force and Moment Relationships)가 크게 변화하며, 장애물 높이를 휠 반경에 대한 상대적인 값으로 평가해야 하는 이유를 보여준다.

강체 휠(Rigid Wheel)이 날카로운 단차(Sharp Step)를 등판할 때 휠이 상향 회전(Upward Rotation)을 시작하면 장애물 모서리(Obstacle Corner)가 순간 회전 중심(Instantaneous Pivot Point)이 될 수 있다. 이러한 전환 과정에서 미끄러짐(Slipping) 없이 연속적인 접촉(Continuous Contact)이 유지된다면 휠 중심(Wheel Center)은 모서리를 중심으로 원형 궤적(Circular Trajectory)을 따라 이동한다. 이때 지지점(Support Point)이 하부 지면에서 장애물 모서리로 이동하기 때문에 필요한 운동은 일반적인 구름 운동(Ordinary Rolling)과 다르다.

이러한 회전 운동(Pivoting Motion)의 기하학적 특성은 휠 중심 변위(Wheel-Center Displacement)의 초기 방향을 결정한다. 장애물 모서리(Obstacle Corner)가 휠 중심보다 낮은 위치에 있으면 전방 회전(Forward Rotation)은 접촉점을 중심으로 하는 운동에서 상향 성분(Upward Component)을 발생시킬 수 있다. 그러나 실제 휠이 장애물을 등판할 수 있는지는 가용 구동 토크(Available Drive Torque), 접지력(Traction), 수직 하중(Normal Loading), 차량 구조를 통해 전달되는 반력(Reactions)에 따라 달라진다.

휠 직경(Wheel Diameter)은 접촉점(Contact Point)과 휠 중심(Wheel Center) 사이의 각도 관계(Angular Relationship)를 변화시킨다. 장애물 높이가 일정할 때 반경을 증가시키면 일반적으로 정규화된 장애물 높이(Normalized Obstacle Height)가 감소하고 접촉각(Contact Angle)이 변화한다. 이는 등판을 위한 기하학적 조건(Geometric Conditions)을 개선할 수 있지만, 큰 휠은 원주에서 동일한 접선력(Tangential Force)을 발생시키기 위해 더 높은 차축 토크(Axle Torque)를 필요로 한다.

접촉각(Contact Angle)은 장애물 모서리(Obstacle Corner)와 휠 중심(Wheel Center)을 연결하는 선을 이용하여 설명할 수 있다. 이 선의 방향(Orientation)은 등판 중 수평 차량 운동(Horizontal Vehicle Motion)과 수직 휠 중심 변위(Vertical Wheel-Center Displacement) 사이의 관계를 결정한다. 서로 다른 정의에서는 수평 지면(Horizontal Ground Plane), 수직축(Vertical Axis), 휠 반경 벡터(Wheel Radius Vector)를 기준으로 사용할 수 있으므로 일관된 각도 정의(Angle Convention)가 필수적이다.

휠 중심보다 높은 장애물(Obstacle)에 접근하는 경우에는 상당히 다른 기하학적 조건(Geometric Condition)이 형성된다. 날카로운 수직 단차(Sharp Vertical Step)의 경우 초기 접촉 시 장애물 모서리(Obstacle Corner)가 더 이상 휠 중심 아래에 위치하지 않으며, 일반적인 전방 구름 운동(Forward Rolling)만으로 등판이 시작된다고 가정할 수 없다. 이러한 상황에서는 특수 기구(Specialized Mechanisms), 서스펜션 관절 운동(Suspension Articulation), 외부 지지력(External Support Forces), 대체 접촉 구성(Alternative Contact Configurations)이 필요할 수 있다.

장애물 기하학(Obstacle Geometry)은 완전한 수직 단차(Perfectly Vertical Step)에만 국한되지 않는다. 둥근 연석(Rounded Curb), 경사면(Inclined Surface), 모따기된 모서리(Beveled Edge), 불규칙한 암석(Irregular Rock)은 서로 다른 접촉 위치(Contact Locations)와 표면 법선 방향(Surface-Normal Directions)을 형성한다. 둥근 장애물은 휠이 전진함에 따라 접촉점이 점진적으로 이동할 수 있지만, 날카로운 모서리는 지지 기하학(Support Geometry)과 접촉 하중(Contact Loading)의 급격한 전환을 발생시킬 수 있다.

장애물 표면의 곡률(Curvature)은 휠과 지형 사이의 국부적 상호작용(Local Interaction)에 영향을 미친다. 장애물의 곡률 반경(Radius of Curvature)이 크면 접촉 전환(Contact Transition)이 완만한 높이 변화(Smooth Elevation Change)를 따라 구르는 운동과 유사할 수 있다. 반면 곡률 반경이 작은 모서리(Small-Radius Edge)는 더욱 집중된 기하학적 전환(Geometric Transition)을 발생시킨다. 이러한 차이는 접촉력 형성(Contact Force Development), 휠 중심 궤적(Wheel-Center Trajectory), 잠재적인 충격 심각도(Impact Severity)에 영향을 미친다.

타이어 변형(Tire Deformation)은 이상적인 강체 휠 접촉 기하학(Ideal Rigid-Wheel Contact Geometry)을 변화시킨다. 공기압 타이어(Pneumatic Tire)와 유연한 휠(Compliant Wheel)은 장애물 표면에 접촉하면서 편평하게 변형될 수 있으며, 이상적인 점 접촉(Idealized Point Contact) 대신 유한한 접촉 영역(Finite Contact Region)을 형성한다. 이러한 변형은 유효 접촉 위치(Effective Contact Location), 국부적인 힘 분포(Local Force Distribution), 순간 구름 거동(Instantaneous Rolling Behavior)을 변화시킨다. 따라서 강체 휠 방정식(Rigid-Wheel Equations)은 변형 가능한 타이어(Deformable Tire)에 대한 예비 근사식(Preliminary Approximation)으로 취급해야 한다.

휠 하중(Wheel Loading)은 타이어 압축(Tire Compression)과 서스펜션 변위(Suspension Displacement)를 통해 접촉 기하학(Contact Geometry)에 영향을 미친다. 수직 하중(Vertical Load)이 증가하면 하중 상태의 휠 반경(Loaded Wheel Radius)이 감소하고 차축(Axle)과 장애물 모서리(Obstacle Corner)의 상대적인 위치가 달라질 수 있다. 등판 중에는 동적 하중 이동(Dynamic Load Transfer)이 이러한 관계를 추가로 변화시킬 수 있다. 따라서 정확한 분석을 위해서는 공칭 직경(Nominal Diameter)에만 의존하지 않고 실제 운용 상태의 휠 치수(Operational Wheel Dimensions)를 사용해야 한다.

접근 방향(Approach Direction)은 또 다른 중요한 기하학적 변수(Geometric Variable)이다. 휠이 진행 방향에 수직인 장애물(Obstacle)을 만나는 경우와 비스듬한 각도(Oblique Angle)로 접근하는 경우에는 서로 다른 접촉 구성(Contact Configuration)이 형성된다. 비스듬한 접촉(Oblique Contact)은 횡방향 힘 성분(Lateral Force Components)을 발생시키며, 특히 장애물 모서리가 불규칙할 경우 조향 교란(Steering Disturbance), 비대칭 하중(Asymmetric Loading), 타이어 측벽 접촉(Sidewall Interaction)을 유발할 수 있다.

다륜 플랫폼(Multiwheel Platform)에서는 각 휠의 장애물 접촉 기하학(Obstacle Contact Geometry)을 나머지 지지점(Support Points)과의 관계까지 포함하여 평가해야 한다. 선행 휠(Leading Wheel)이 단차(Step)에 접촉할 때 다른 휠은 계속해서 섀시(Chassis)를 지지하고 추진할 수 있다. 이러한 휠의 힘은 선행 휠의 유효 하중(Effective Loading)과 등판 조건(Climbing Conditions)에 영향을 미치므로 단일 휠 기하학(Single-Wheel Geometry)만으로 전체 차량의 장애물 통과 능력(Vehicle Traversal Capability)을 예측할 수 없다.

휠베이스(Wheelbase)와 차축 간격(Axle Spacing)은 장애물 통과 중 접촉 순서(Contact Sequence)에 영향을 미친다. 짧은 휠베이스(Short Wheelbase)는 연속된 휠이 동일한 장애물에 접촉할 때 차량 피치(Vehicle Pitch)의 빠른 변화를 발생시킬 수 있다. 긴 차축 간격(Longer Axle Spacing)은 이러한 접촉 사건(Contact Events)을 시간적으로 분리할 수 있지만, 다른 차체 지상고 제약조건(Chassis-Clearance Constraints)을 발생시킬 수 있다. 따라서 휠 직경은 차량의 종방향 기하학(Longitudinal Vehicle Geometry) 및 서스펜션 스트로크(Suspension Travel)와 조화롭게 설계해야 한다.

지상고(Ground Clearance)와 장애물 접촉 기하학(Obstacle Contact Geometry)은 서로 관련되어 있지만 구별되는 설계 고려사항(Design Considerations)이다. 휠이 장애물을 등판할 수 있을 만큼 충분한 직경을 가지고 있더라도 섀시(Chassis)는 바닥 접촉(Bottoming)이나 간섭(Interference)에 취약할 수 있다. 반대로 차체 하부 지상고(Underbody Clearance)가 충분하더라도 휠이 등판을 시작할 수 있다는 보장은 없다. 따라서 휠 접촉 실현 가능성(Wheel-Contact Feasibility)과 섀시 지상고(Chassis Clearance)를 각각 독립적으로 검증해야 한다.

장애물 접촉 기하학(Obstacle Contact Geometry)은 통과 과정에서 충격 발생 시점(Impact Onset)에도 영향을 미친다. 이동 중인 휠이 날카로운 모서리(Sharp Edge)에 접촉하면 접촉 구속조건(Contact Constraints)의 급격한 변화로 인해 과도력(Transient Forces)이 발생할 수 있다. 큰 휠은 주어진 장애물의 기하학적 심각도(Geometric Severity)를 감소시킬 수 있지만, 충격 크기(Impact Magnitude)는 접근 속도(Approach Speed), 타이어 강성(Tire Stiffness), 서스펜션 응답(Suspension Response), 충돌에 참여하는 유효 질량(Effective Mass)에 따라서도 달라진다.

변형 가능한 지형(Deformable Terrain)에서는 휠이 힘을 가함에 따라 장애물 경계(Obstacle Boundary)가 변화할 수 있다. 토양(Soil), 자갈(Gravel), 느슨한 잔해(Loose Rubble)는 접촉 중 붕괴(Collapse), 다짐(Compaction), 이동(Shift)이 발생할 수 있으며, 고정된 기하학적 회전 중심(Fixed Geometric Pivot) 대신 지속적으로 변화하는 접촉점(Evolving Contact Points)을 형성한다. 이러한 환경에서는 실제 휠 운동(Realistic Wheel Motion)을 예측하기 위해 장애물 기하학을 지반역학(Terramechanics) 및 접촉 변형 모델(Contact Deformation Models)과 결합해야 한다.

기하학적 분석(Geometric Analysis)에서는 장애물 접촉 실현 가능성(Obstacle Contact Feasibility)과 힘에 의해 제한되는 등판 능력(Force-Limited Climbing Capability)을 구별해야 한다. 유리한 접촉각(Contact Angle)이 충분한 모터 토크(Motor Torque)나 마찰력(Friction)을 보장하지 않으며, 충분한 토크가 모든 기하학적 제약조건(Geometric Constraints)을 극복할 수 있는 것도 아니다. 공학적 평가(Engineering Evaluation)에서는 휠 반경(Wheel Radius), 장애물 치수(Obstacle Dimensions), 접촉 방향(Contact Orientation), 가용 접지력(Available Traction), 차량 지지 조건(Vehicle Support Conditions)을 일관된 기계적 모델(Mechanical Model) 안에서 통합해야 한다.

시뮬레이션(Simulation)은 다양한 휠 직경(Wheel Diameters)과 지형 형상(Terrain Profiles)에 대한 휠-장애물 접촉(Wheel-Obstacle Contact)을 분석하는 실용적인 방법을 제공한다. 강체 모델(Rigid-Body Model)은 기본 접촉 궤적(Baseline Contact Trajectories)과 기하학적 한계(Geometric Limits)를 설정할 수 있으며, 유연 접촉 모델(Compliant Contact Model)은 타이어 변형(Tire Deformation)과 충격 거동(Impact Behavior)을 표현할 수 있다. 시뮬레이션 결과는 측정된 휠 중심 운동(Wheel-Center Motion), 접촉력(Contact Forces), 실제 장애물 통과 결과(Actual Traversal Outcomes)를 통해 검증해야 한다.

실험적 평가(Experimental Evaluation)에서는 장애물 치수(Obstacle Dimensions)를 절대 높이(Absolute Height)와 휠 반경에 대한 정규화 높이(Normalized Height Relative to Wheel Radius)로 모두 표현해야 한다. 측정 항목에는 접근 속도(Approach Speed), 휠 직경(Wheel Diameter), 하중 반경(Loaded Radius), 접촉 순서(Contact Sequence), 휠 미끄러짐(Wheel Slip), 섀시 운동(Chassis Motion)이 포함되어야 한다. 일관된 시험 조건(Consistent Test Conditions)을 적용하면 구동계 성능(Drivetrain Capability), 서스펜션 거동(Suspension Behavior), 표면 마찰(Surface Friction)의 변화로 발생한 효과와 기하학적 개선 효과(Geometric Improvements)를 구별할 수 있다.

휠 직경(Wheel Diameter)과 장애물 접촉 기하학(Obstacle Contact Geometry)은 궁극적으로 지형 통과(Terrain Traversal)의 기하학적 기초(Geometric Foundation)를 형성한다. 큰 휠은 일반적으로 일정한 장애물(Fixed Obstacle)에 대해 상대적으로 유리한 기하학적 조건을 제공하지만, 전체 이동 성능(Mobility Performance)은 힘(Forces), 변형(Deformation), 서스펜션(Suspension), 차량 구성(Vehicle Configuration)에 따라 결정된다. 엄격한 설계 프로세스(Rigorous Design Process)는 토크 요구사항(Torque Requirements), 충격 응답(Impact Response), 시스템 수준의 통과 한계(System-Level Traversal Limits)를 평가하기 전에 기하학적 관계를 이용하여 실현 가능한 구성(Feasible Configurations)을 식별한다.

## 05.04 Wheel Diameter and Required Climbing Torque

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 이동로봇(Mobile Robot)이 단차(Step), 연석(Curb), 강체 장애물(Rigid Obstacle)을 등판하는 데 필요한 구동 토크(Drive Torque)를 결정하는 핵심 매개변수이다. 등판 토크(Climbing Torque)는 휠 반경(Wheel Radius), 장애물 높이(Obstacle Height), 수직 하중(Normal Loading), 접촉 기하학(Contact Geometry), 구동계(Drivetrain)를 통해 전달되는 힘에 따라 달라진다. 이러한 관계를 이해하면 엔지니어는 기하학적 등판 능력(Geometric Climbing Capability)과 성공적인 장애물 통과(Obstacle Traversal)에 필요한 기계적 작용(Mechanical Effort)을 구별할 수 있다.

평지(Level Ground)에서 일반적인 구름 운동(Ordinary Rolling)을 수행할 때 구동 토크(Drive Torque)는 주로 구름 저항(Rolling Resistance), 가속 요구사항(Acceleration Demands), 구동계 손실(Drivetrain Losses)을 보상한다. 휠이 수직 장애물(Vertical Obstacle)에 접촉하면 접촉점(Contact Point)이 일시적인 회전 중심(Temporary Pivot)이 될 수 있으므로 기계적 조건(Mechanical Conditions)이 변화한다. 이때 모터(Motor)는 중력 저항(Gravitational Resistance)과 기타 저항 하중(Opposing Loads)을 극복하면서 휠 중심(Wheel Center)을 상승시키기에 충분한 토크와 힘을 발생시켜야 한다.

단순화된 강체 휠 모델(Simplified Rigid-Wheel Model)은 등판 토크(Climbing Torque)를 추정하기 위한 초기 기준을 제공한다. 반경 R인 휠이 높이 h의 수직 단차(Vertical Step)에 접근하며 h가 R보다 작은 경우를 고려한다. 휠은 등판 중 해당 휠에 배분되는 중력 하중(Gravitational Contribution)을 나타내는 유효 수직 하중(Effective Vertical Load) W를 지지한다. 장애물 모서리(Obstacle Corner)는 고정 회전 중심(Fixed Pivot)으로 취급하며, 초기 분석에서는 타이어 변형(Tire Deformation)을 무시한다.

초기 모서리 접촉 구성(Initial Corner-Contact Configuration)에서 휠 중심(Wheel Center)과 장애물 모서리(Obstacle Corner) 사이의 수직 거리(Vertical Separation)는 R에서 h를 뺀 값이다. 이에 대응하는 수평 거리(Horizontal Separation)는 2Rh에서 h의 제곱을 뺀 값의 제곱근이다. 이 수평 거리는 장애물 모서리를 기준으로 하는 중력 모멘트 암(Gravitational Moment Arm)을 결정하며, 초기 상승 단계(Initial Lifting Phase)의 저항 모멘트(Resisting Moment)를 추정하기 위한 기하학적 기준을 제공한다.

장애물 모서리(Obstacle Corner)를 기준으로 하는 중력 저항 모멘트(Gravitational Resisting Moment)는 유효 수직 하중(Effective Vertical Load) W에 휠 중심과 모서리 사이의 수평 거리(Horizontal Separation)를 곱한 값으로 근사할 수 있다. 따라서 휠에 차축 토크(Axle Torque)가 작용하고 추가적인 보조 모멘트(Assisting Moment)가 없는 단순화된 준정적 모델(Quasi-Static Model)에서 요구 토크(Required Torque)는 T = W × √(2Rh − h²)로 표현된다. 이 식은 기본 추정값(Baseline Estimate)이며 모든 차량에 적용되는 보편적인 토크 요구사항(Universal Vehicle-Level Torque Requirement)은 아니다.

단순화된 관계(Simplified Relationship)는 휠 직경(Wheel Diameter)만으로 등판 토크(Climbing Torque)를 평가할 수 없음을 보여준다. 휠 반경(Wheel Radius)이 일정할 때 장애물 높이(Obstacle Height)가 증가하면 중력 모멘트 암(Gravitational Moment Arm)과 접촉 구성(Contact Configuration)이 변화한다. 모멘트 암은 장애물 높이가 휠 반경과 같아질 때 최대값에 도달하므로, 전체 기하학적 범위(Geometric Range)에서 토크 관계가 반드시 단조적(Monotonic)으로 변화하는 것은 아니다.

휠 반경(Wheel Radius)보다 작은 일정한 장애물 높이(Obstacle Height)에 대해 휠 반경을 증가시키면 단순화된 모서리 회전 중심 모델(Corner-Pivot Model)에서 수평 중력 모멘트 암(Horizontal Gravitational Moment Arm)이 증가한다. 따라서 큰 휠(Large Wheel)은 장애물 접촉 기하학(Obstacle-Contact Geometry)이 일반적으로 더 유리하더라도 동일한 유효 수직 하중(Effective Vertical Load)을 지탱하기 위해 더 높은 직접 차축 토크(Direct Axle Torque)를 필요로 할 수 있다. 이러한 차이는 큰 휠의 장점을 해석할 때 필수적으로 고려해야 한다.

기하학적 등판 능력(Geometric Climbing Capability)의 개선과 토크 요구량(Torque Demand)의 증가 사이에 나타나는 겉보기 모순(Apparent Contradiction)은 힘의 방향(Force Direction)과 토크 크기(Torque Magnitude)를 구별하면 이해할 수 있다. 큰 휠은 동일한 장애물을 더 유리한 정규화 높이(Normalized Height)에서 만나지만, 토크는 힘(Force)과 모멘트 암(Moment Arm)의 곱이다. 따라서 기하학적 접근 가능성(Geometric Accessibility), 요구 차축 토크(Required Axle Torque), 가용 접지력(Available Traction)을 서로 구별하면서 상호작용하는 설계 제약조건(Design Constraints)으로 평가해야 한다.

실제 장애물 통과(Obstacle Traversal) 과정에서 유효 휠 하중(Effective Wheel Load) W는 일정하게 유지되는 경우가 드물다. 선행 휠(Leading Wheel)이 단차(Step)에 접촉하면 차량 피치(Vehicle Pitch), 서스펜션 변위(Suspension Displacement), 하중 이동(Load Transfer)에 의해 휠 사이의 수직력(Normal Forces)이 재분배된다. 다륜 로봇(Multiwheel Robot)에서는 정적 휠 하중(Static Wheel Loading)과 등판 중 실제로 지지하는 유효 하중(Effective Load) 사이에 상당한 차이가 발생할 수 있으므로 차량 수준의 힘 분석(Vehicle-Level Force Analysis)이 필요하다.

4륜 플랫폼(Four-Wheel Platform)과 6륜 플랫폼(Six-Wheel Platform)에서는 다른 구동 휠(Driven Wheels)이 선행 휠의 등판 중에도 전방 추진력(Forward Propulsion)을 제공할 수 있다. 이러한 추가적인 힘은 섀시(Chassis)를 통해 보조 모멘트(Assisting Moment)를 발생시켜 등판 중인 휠에 필요한 토크를 감소시킬 수 있다. 그러나 실제 하중 분포(Load Distribution)는 휠베이스(Wheelbase), 차축 간격(Axle Spacing), 서스펜션 유연성(Suspension Compliance), 지형 접촉(Terrain Contact), 구동계 협조 제어(Drivetrain Coordination)에 따라 달라진다.

완전한 자유물체도 분석(Free-Body Analysis)에는 휠 중량(Wheel Weight), 섀시 반력(Chassis Reactions), 장애물 접촉력(Obstacle Contact Forces), 구동 토크(Drive Torque), 다른 휠에서 발생하는 보조력(Assisting Forces)을 포함해야 한다. 장애물 모서리에서 발생하는 접촉 반력(Contact Reaction)은 일반적으로 수평 성분(Horizontal Component)과 수직 성분(Vertical Component)을 가진다. 이러한 힘의 크기는 평형 조건(Equilibrium Conditions)과 접촉 가정(Contact Assumptions)에 따라 결정되며, 가용 마찰력(Available Friction)은 미끄러짐 없이 가정된 접촉 구성(Contact Configuration)을 유지할 수 있는지를 결정한다.

접지력 한계(Traction Limitations)는 모터가 충분한 이론적 토크(Theoretical Torque)를 제공하더라도 등판을 방해할 수 있다. 휠-지면 접촉면(Wheel-Ground Interface)은 등판 운동(Climbing Motion)을 유지하는 데 필요한 힘을 전달할 수 있어야 한다. 가용 마찰력(Available Friction)이나 토양 전단 강도(Soil Shear Strength)가 부족하면 휠 공회전(Wheel Spin), 미끄러짐(Sliding), 의도한 회전 중심 조건(Pivot Condition)의 상실이 발생할 수 있다. 따라서 토크 용량(Torque Capacity)과 접지력 용량(Traction Capacity)은 독립적으로 검증해야 한다.

모터 토크(Motor Torque)는 휠 수준의 요구사항(Wheel-Level Requirements)과 비교하기 전에 전체 구동계(Complete Drivetrain)를 통해 환산해야 한다. 감속기(Gear Reduction)는 기계적 효율(Mechanical Efficiency)과 운용 한계(Operating Limits)의 제약을 받으면서 출력 토크(Output Torque)를 증가시키고 회전 속도(Rotational Speed)를 감소시킨다. 실제 사용 가능한 차축 토크(Usable Axle Torque)는 모터 토크, 감속비(Gearbox Ratio), 구동계 효율(Drivetrain Efficiency), 연속 운전 및 피크 운전 능력(Continuous and Peak Operating Capabilities)을 포함한 부품 정격(Component Ratings)에 따라 결정된다.

최대 등판 토크(Peak Climbing Torque)는 장애물 통과(Obstacle Traversal)의 짧은 구간에서만 필요할 수 있지만, 연속 토크(Continuous Torque)는 반복적인 장애물 통과나 장시간 경사면 주행(Extended Slope Operation)의 지속 가능성을 결정한다. 모터 선정(Motor Selection)에서는 과도 토크 능력(Transient Torque Capability)과 열적 한계(Thermal Limits)를 구별해야 한다. 충분한 피크 토크(Peak Torque)를 발생시킬 수 있는 구동계라도 등판이 빈번하게 반복되거나 높은 하중이 지속되면 과열(Overheating)이 발생할 수 있다.

휠 직경(Wheel Diameter)은 등판 중 모터 운전점(Motor Operating Point)에도 영향을 미친다. 큰 휠은 이상적인 구름 조건(Ideal Rolling Conditions)에서 동일한 차량 속도(Vehicle Speed)를 유지하는 데 더 낮은 각속도(Angular Velocity)를 필요로 하지만, 특정 힘 요구사항(Force Requirements)에 대해서는 더 높은 차축 토크(Axle Torque)가 필요할 수 있다. 따라서 선정된 기어비(Gear Ratio)는 목표 임무(Intended Mission) 전반에서 속도 성능(Speed Capability), 등판 성능(Climbing Performance), 모터 효율(Motor Efficiency), 허용 가능한 열적 거동(Acceptable Thermal Behavior)의 균형을 유지해야 한다.

동적 등판(Dynamic Climbing)은 준정적 중력 평형(Quasi-Static Gravitational Balance)을 넘어서는 추가적인 토크 요구사항(Torque Requirements)을 발생시킨다. 휠 각가속도(Wheel Angular Acceleration), 차량 피치 각가속도(Vehicle Pitch Acceleration), 서스펜션 운동(Suspension Motion), 충격력(Impact Forces)은 순간 하중(Instantaneous Loading)을 변화시킬 수 있다. 높은 접근 속도(Approach Speed)에서는 관성 효과(Inertial Effects)가 일시적으로 상향 운동(Upward Motion)을 보조하거나 구조 하중(Structural Loading)을 증가시킬 수 있으므로 신뢰할 수 있는 구동계 용량 산정(Drivetrain Sizing)을 위해 동역학 분석(Dynamic Analysis)이 필요하다.

타이어 유연성(Tire Compliance)은 유효 휠 반경(Effective Wheel Radius)과 장애물 접촉 기하학(Obstacle Contact Geometry)을 모두 변화시킨다. 공기압 타이어(Pneumatic Tire)는 장애물 모서리(Obstacle Corner)를 감싸는 형태로 변형되어 접촉력(Contact Forces)의 위치와 분포를 변경할 수 있다. 이러한 거동은 국부적인 충격 심각도(Localized Impact Severity)를 감소시킬 수 있지만, 에너지 손실(Energy Losses)과 요구 토크(Required Torque)의 변화도 발생시킬 수 있다. 따라서 강체 휠 방정식(Rigid-Wheel Equations)을 유연한 타이어(Compliant Tire)에 적용할 때는 보정(Calibration)이 필요하다.

장애물 형상(Obstacle Shape)은 등판 토크(Climbing Torque)에 큰 영향을 미친다. 날카로운 수직 단차(Sharp Vertical Step)는 집중된 접촉 전환(Concentrated Contact Transition)을 발생시키지만, 둥근 연석(Rounded Curb)과 경사면(Inclined Surface)은 높이 변화를 더 긴 이동 거리(Travel Distance)에 걸쳐 분산시킨다. 따라서 최대 높이(Maximum Height)가 동일한 장애물이라도 곡률(Curvature), 경사(Slope), 표면 특성(Surface Characteristics)이 다르면 요구 토크 프로파일(Required Torque Profile)이 상당히 달라질 수 있다.

변형 가능한 지형(Deformable Terrain)에서는 등판 저항(Climbing Resistance)에 토양 다짐(Soil Compaction), 침하(Sinkage), 재료 변위(Material Displacement)와 같은 추가적인 효과가 포함된다. 지형이 변형됨에 따라 접촉점(Contact Point)이 이동할 수 있으므로 고정된 기하학적 회전 중심(Fixed Geometric Pivot)을 사용할 수 없게 된다. 이러한 조건에서는 적절한 지반역학 모델(Terramechanics Models)을 사용하여 휠 토크 요구사항(Wheel Torque Requirements)을 추정하고 실험적 측정(Experimental Measurements)을 통해 검증해야 한다.

실용적인 토크 용량 산정 절차(Torque-Sizing Procedure)는 차량 질량(Vehicle Mass), 적재하중 분포(Payload Distribution), 휠 직경(Wheel Diameter), 최대 지정 장애물 높이(Maximum Specified Obstacle Height)를 정의하는 것에서 시작한다. 엔지니어는 등판 중인 휠에 작용하는 유효 하중(Effective Load)을 추정하고 관련 접촉 기하학(Contact Geometry)을 결정한 다음 예비 저항 모멘트(Preliminary Resisting Moments)를 계산한다. 이후 서스펜션 거동(Suspension Behavior), 다륜 보조력(Multiwheel Assistance), 접지력 제약조건(Traction Constraints), 구동계 손실(Drivetrain Losses)을 반영하여 추정값을 정교화한다.

안전 여유(Safety Margins)는 적재하중(Payload), 타이어 치수(Tire Dimensions), 장애물 기하학(Obstacle Geometry), 마찰(Friction), 동적 하중(Dynamic Loading)의 불확실성을 고려해야 한다. 그러나 과도한 토크 여유(Excessive Torque Margins)는 모터 크기(Motor Size), 감속기 질량(Gearbox Mass), 에너지 소비(Energy Consumption), 시스템 비용(System Cost)을 증가시킬 수 있다. 공학적 최적화(Engineering Optimization)에서는 측정된 변동성(Measured Variability), 운전 듀티 사이클(Operating Duty Cycles), 부품 정격(Component Ratings), 허용 가능한 고장 위험(Acceptable Failure Risk)을 기준으로 정당화된 여유를 설정해야 한다.

시뮬레이션(Simulation)은 휠 직경(Wheel Diameters), 장애물 높이(Obstacle Heights), 차량 구성(Vehicle Configurations), 서스펜션 설정(Suspension Settings)에 따른 등판 토크(Climbing Torque)를 평가할 수 있다. 다물체 모델(Multibody Models)은 하중 이동(Load Transfer)과 섀시 운동(Chassis Motion)을 표현하며, 접촉 모델(Contact Models)은 휠-장애물 상호작용(Wheel-Obstacle Interaction)을 재현한다. 예측된 최대 토크(Predicted Torque Peaks)는 통제된 장애물 시험(Controlled Obstacle Tests)에서 측정한 모터 전류(Motor Current), 차축 토크(Axle Torque), 휠 속도(Wheel Speed), 차량 운동(Vehicle Motion)과 비교해야 한다.

실험적 검증(Experimental Validation)에서는 모터 토크(Motor Torque)와 실제 휠 토크(Actual Wheel Torque)를 구별하고, 명령 토크(Commanded Torque)와 실제 전달된 기계적 출력(Delivered Mechanical Output)을 분리해야 한다. 측정 항목에는 장애물 높이(Obstacle Height), 하중 상태의 휠 반경(Loaded Wheel Radius), 차량 질량(Vehicle Mass), 접근 속도(Approach Speed), 휠 미끄러짐(Wheel Slip), 등판 지속 시간(Climbing Duration)이 포함되어야 한다. 대표적인 하중 조건(Representative Loading Conditions)에서 반복 시험(Repeated Tests)을 수행하면 피크 토크 용량(Peak Torque Capacity)과 지속적인 구동계 성능(Sustained Drivetrain Performance)을 모두 평가할 수 있는 근거를 확보할 수 있다.

휠 직경(Wheel Diameter)과 요구 등판 토크(Required Climbing Torque)는 궁극적으로 통합된 이동성 설계 프레임워크(Unified Mobility Design Framework) 안에서 함께 고려해야 한다. 큰 휠은 장애물에 대한 기하학적 접근성(Geometric Access)을 개선할 수 있지만, 차축에서 요구되는 토크를 자동으로 감소시키지는 않는다. 신뢰할 수 있는 설계(Reliable Design)는 접촉 기하학(Contact Geometry), 중력 모멘트(Gravitational Moments), 접지력 한계(Traction Limits), 구동계 특성(Drivetrain Characteristics), 다륜 하중 분담(Multiwheel Load Sharing)을 통합하여 검증된 등판 성능 범위(Validated Climbing Performance Envelope)를 설정한다.

## 05.05 Wheel Diameter and Impact Response

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 자율이동로봇(Autonomous Mobile Robot, AMR)이 단차(Step), 연석(Curb), 포트홀(Pothole), 암석(Rock) 및 기타 지형 불규칙성(Terrain Irregularities)을 만났을 때 충격 응답(Impact Response)에 영향을 미치는 핵심 요소이다. 충격 응답은 이동 중인 휠이 접촉 기하학(Contact Geometry)의 급격한 변화에 직면했을 때 기계적 힘(Mechanical Forces)과 운동(Motion)이 어떻게 변화하는지를 설명한다. 휠 반경(Wheel Radius), 차량 속도(Vehicle Speed), 타이어 강성(Tire Stiffness), 서스펜션 특성(Suspension Characteristics), 지지 질량(Supported Mass)이 복합적으로 작용하여 충격 하중(Impact Loading)의 크기와 지속 시간을 결정한다.

휠이 장애물(Obstacle)에 접근하면 접촉 조건(Contact Condition)은 상대적으로 안정적인 구름 운동(Stable Rolling)에서 힘이 급격하게 변화하는 과도 상호작용(Transient Interaction)으로 전환된다. 장애물은 휠에 반력(Reaction Force)을 발생시키며, 이 힘은 차축(Axle), 서스펜션(Suspension), 섀시(Chassis), 적재 구조(Payload Structure)를 통해 전달된다. 그 결과 수직 가속도(Vertical Acceleration), 피치 운동(Pitch Motion), 구조 진동(Structural Vibration), 일시적인 휠 하중 변화(Temporary Changes in Wheel Loading)가 발생할 수 있다.

휠 직경(Wheel Diameter)은 장애물 접촉의 기하학적 심각도(Geometric Severity)에 영향을 미친다. 장애물 높이(Obstacle Height)가 일정할 때 큰 휠(Large Wheel)은 일반적으로 반경에 대한 정규화 장애물 높이(Normalized Obstacle Height)가 더 작다. 이에 따라 휠 중심 궤적(Wheel-Center Trajectory)의 변화가 더 완만해지고 접촉 전환(Contact Transition)의 급격함이 감소할 수 있다. 작은 휠(Small Wheel)은 동일한 장애물을 더 불리한 기하학적 관계(Geometric Relationship)에서 만나므로 더 강한 충격 가진(Impact Excitation)이 발생할 가능성이 있다.

장애물 높이(Obstacle Height)와 휠 반경(Wheel Radius)의 관계는 충격 분석(Impact Analysis)을 위한 유용한 무차원 매개변수(Dimensionless Parameter)를 제공한다. 장애물 높이가 휠 반경에 비해 크면 장애물을 통과하기 위해 휠 운동 방향(Wheel Motion Direction)이 더 크게 변화해야 한다. 상대적인 장애물 높이가 감소하면 일반적으로 휠은 더 완만한 기하학적 궤적(Geometric Trajectory)을 따라 이동한다. 이러한 관계는 서로 다른 휠 직경에 따른 충격 특성(Impact Characteristics)을 비교하기 위한 초기 기준을 제공한다.

접근 속도(Approach Speed)는 충격 심각도(Impact Severity)에 상당한 영향을 미친다. 속도가 높을수록 휠은 더 큰 운동에너지(Kinetic Energy)를 가진 상태로 장애물에 도달하며, 서스펜션과 타이어가 반응할 수 있는 시간은 감소한다. 그 결과 장애물 기하학(Obstacle Geometry)이 동일하더라도 접촉력이 크게 증가할 수 있다. 큰 휠은 접촉 기하학(Contact Geometry)을 개선할 수 있지만, 과도한 통과 속도(Traversal Speed)에서 발생하는 동적 효과(Dynamic Effects)를 제거할 수는 없다.

차량 운동과 관련된 운동에너지(Kinetic Energy)는 질량(Mass)과 속도(Velocity)에 따라 결정되며, 속도는 제곱의 형태로 영향을 미친다. 따라서 접근 속도가 증가하면 장애물 접촉 과정에서 발생하는 에너지가 비례 이상으로 크게 증가할 수 있다. 엔지니어는 기하학적 장점(Geometric Advantages)만으로 충분한 충격 보호(Impact Protection)가 제공된다고 가정하지 말고, 휠 직경과 함께 운용 속도 제한(Operational Speed Limits)을 평가해야 한다.

타이어 강성(Tire Stiffness)은 장애물 접촉 중 접촉력이 얼마나 빠르게 형성되는지를 결정한다. 상대적으로 단단한 타이어(Rigid Tire)는 변형이 제한되므로 충격 하중(Impact Loading)의 더 큰 부분을 휠 구조(Wheel Structure)에 직접 전달할 수 있다. 유연한 공기압 타이어(Compliant Pneumatic Tire)는 장애물 형상에 맞춰 변형되면서 유효 접촉 시간(Effective Contact Duration)을 증가시키고 최대 충격력(Peak Force)의 전달을 감소시킬 수 있다. 그러나 과도한 변형은 에너지 손실(Energy Losses)을 증가시키고 차량 안정성(Vehicle Stability)에 영향을 미칠 수 있다.

타이어 변형(Tire Deformation)과 수직 하중(Vertical Loading)은 접촉 기하학(Contact Geometry)을 변화시키므로 충격 중 유효 구름 반경(Effective Rolling Radius)도 달라진다. 공칭적으로 원형인 타이어(Nominally Circular Tire)는 장애물이나 지지 표면(Supporting Surface)에 접촉하면서 일시적으로 편평해질 수 있으며, 이로 인해 차축(Axle)에 대한 접촉 영역(Contact Region)의 위치가 변화한다. 이러한 변화는 순간적인 휠 중심 궤적(Instantaneous Wheel-Center Trajectory), 접촉력 방향(Contact Force Direction), 구동계를 통해 전달되는 기계적 응답(Mechanical Response)에 영향을 미친다.

서스펜션 특성(Suspension Characteristics)은 충격력이 이동로봇을 통해 전달되는 방식에 큰 영향을 미친다. 스프링 강성(Spring Stiffness)은 서스펜션 변위(Suspension Displacement)와 복원력(Restoring Force) 사이의 관계를 결정하며, 감쇠(Damping)는 진동 에너지(Vibration Energy)의 소산을 제어한다. 적절하게 설계된 서스펜션은 섀시와 적재물에 전달되는 최대 가속도(Peak Acceleration)를 감소시킬 수 있다. 그러나 서스펜션 스트로크(Suspension Travel)가 부족하거나 강성이 지나치게 높으면 충격 전달이 심해지고 기계적 바닥 닿음(Mechanical Bottoming)이 발생할 수 있다.

휠 직경(Wheel Diameter)과 서스펜션 스트로크(Suspension Travel)는 기계적 통합(Mechanical Integration) 과정에서 함께 고려해야 한다. 큰 휠은 장애물 접촉 기하학(Obstacle-Contact Geometry)을 개선할 수 있지만, 서스펜션 압축(Compression)과 신장(Extension) 전 구간에서 충분한 간극(Clearance)이 확보되어야 한다. 휠이나 타이어가 섀시, 보호 구조물(Protective Structures), 주변 부품과 간섭하면 예상했던 이동성 이점(Mobility Advantage)이 사라질 수 있다. 따라서 최대 동적 변위(Maximum Dynamic Displacement) 조건에서 휠 전체 외형 공간(Wheel Envelope)을 평가해야 한다.

충격 하중(Impact Loading)은 휠 허브(Wheel Hub), 베어링(Bearing), 차축(Axle Shaft), 서스펜션 연결부(Suspension Joint), 섀시 장착 지점(Chassis Mounting Point)에 일시적인 응력 집중(Transient Stress Concentration)을 발생시킬 수 있다. 이러한 하중에 반복적으로 노출되면 개별 충격이 부품의 정적 강도 한계(Static Strength Limit)보다 낮더라도 피로 손상(Fatigue Damage)이 가속화될 수 있다. 따라서 기계 설계(Mechanical Design)에서는 최대 충격 하중(Maximum Impact Load)과 반복적인 지형 상호작용(Repeated Terrain Interaction)에 따른 누적 영향을 모두 고려해야 한다.

회전 관성(Rotational Inertia)이 충격 응답에 미치는 영향도 중요하다. 큰 휠은 구조와 재료 분포(Material Distribution)에 따라 더 큰 질량과 회전 관성을 가질 수 있다. 이러한 특성은 충격 접촉 중 각가속도(Angular Acceleration)와 휠 회전 운동(Wheel Rotation) 및 차량 병진 운동(Vehicle Translation) 사이의 에너지 교환에 영향을 미친다. 경량 휠 구조(Lightweight Wheel Construction)는 회전 관성을 줄일 수 있지만, 구조 강도(Structural Strength)와 충격 저항(Impact Resistance)은 충분히 유지되어야 한다.

다륜 차량 구성(Multiwheel Vehicle Configuration)은 장애물 접촉 과정에서 추가적인 상호작용을 발생시킨다. 한 휠에 충격이 발생하면 해당 하중은 섀시와 서스펜션을 통해 다른 휠로 재분배될 수 있다. 이러한 하중 재분배(Load Redistribution)의 크기는 휠베이스(Wheelbase), 윤거(Track Width), 서스펜션 관절 운동(Suspension Articulation), 차량 질량 분포(Vehicle Mass Distribution)에 따라 달라진다. 큰 휠은 개별 장애물 접촉 성능을 개선할 수 있지만, 전체 차량의 충격 응답은 시스템 수준(System Level)에서 평가해야 한다.

장애물을 비대칭적으로 통과하면 차량의 피치(Pitch)와 롤(Roll) 운동이 발생할 수 있다. 단일 휠이 높은 장애물에 접촉하면 차량 무게중심(Center of Gravity)을 기준으로 일시적인 모멘트(Transient Moment)가 발생할 수 있다. 장애물이 플랫폼의 한쪽에만 영향을 미치는 경우 횡방향 하중 이동(Lateral Load Transfer)과 롤 가속도(Roll Acceleration)가 발생할 수 있다. 휠 직경, 서스펜션 기하학(Suspension Geometry), 윤거, 무게중심 높이(Center-of-Gravity Height)는 이러한 응답에 복합적으로 영향을 미친다.

적재물 민감도(Payload Sensitivity)는 산업용 및 실외 이동로봇(Industrial and Outdoor Mobile Robot)에서 중요한 고려사항이다. 카메라(Camera), 라이다 센서(LiDAR Sensor), 컴퓨팅 시스템(Computing System), 배터리(Battery), 정밀 계측 장비(Precision Instrument)는 반복적인 진동과 충격 가속도(Impact Acceleration)의 영향을 받을 수 있다. 기계 구조(Mechanical Structure)가 손상되지 않더라도 과도한 진동은 센서 측정값(Sensor Measurements)의 품질을 저하시키고, 전기적 연결부(Electrical Connections)를 불안정하게 만들며, 인식 및 위치추정 시스템(Perception and Localization Systems)의 신뢰성을 감소시킬 수 있다.

충격 응답(Impact Response)은 휠 직경만으로 결정되지 않으며 장애물 형상(Obstacle Shape)도 접촉 전환(Contact Transition)에 영향을 미친다. 날카로운 모서리(Sharp Edge)는 둥근 표면(Rounded Surface)이나 완만한 경사로(Gradual Ramp)보다 일반적으로 접촉 조건의 급격한 변화를 발생시킨다. 암석과 잔해(Rocks and Rubble)는 불규칙한 접촉 위치(Irregular Contact Locations)와 연속적인 다중 충격(Successive Impacts)을 유발할 수 있다. 따라서 단일한 이상적 단차(Idealized Step)만을 기준으로 하지 않고 대표적인 장애물 형상(Representative Obstacle Profiles)을 대상으로 휠 직경을 평가해야 한다.

변형 가능한 지형(Deformable Terrain)에서는 하중에 의해 장애물과 지지 지면(Supporting Ground)의 형상이 변화할 수 있으므로 충격 응답이 더욱 복잡해진다. 토양(Soil), 자갈(Gravel), 느슨한 지면(Loose Surface)은 다짐(Compaction)과 재료 변위(Material Displacement)를 통해 충격 에너지(Impact Energy)의 일부를 흡수할 수 있다. 그러나 불균일한 변형은 휠 지지 상태(Wheel Support Condition)와 차량 가속도(Vehicle Acceleration)의 급격한 변화를 발생시킬 수도 있다. 이러한 영향을 정확하게 표현하려면 적절한 지형 상호작용 모델(Terrain Interaction Model)이 필요하다.

충격 에너지 소산(Impact Energy Dissipation)은 타이어 변형(Tire Deformation), 서스펜션 감쇠(Suspension Damping), 구조 진동(Structural Vibration), 마찰(Friction), 국부적인 재료 변형(Local Material Deformation) 등 여러 메커니즘을 통해 발생한다. 각 메커니즘에 에너지가 분배되는 방식은 최대 충격력(Peak Force), 진동 지속 시간(Vibration Duration), 열적 거동(Thermal Behavior)에 영향을 미친다. 최대 가속도(Peak Acceleration)를 최소화하는 설계라도 장시간 운용 임무(Long Operating Mission)에서는 상당한 내부 에너지 소산과 반복적인 기계적 하중이 발생할 수 있다.

실용적인 충격 평가(Impact Evaluation)에서는 휠 직경, 차량 질량(Vehicle Mass), 적재하중(Payload), 장애물 높이(Obstacle Height), 장애물 형상(Obstacle Shape), 접근 속도(Approach Speed), 타이어 강성(Tire Stiffness), 서스펜션 매개변수(Suspension Parameters)를 함께 고려해야 한다. 측정 항목에는 수직 가속도(Vertical Acceleration), 휠 중심 변위(Wheel-Center Displacement), 서스펜션 스트로크(Suspension Travel), 접촉력(Contact Force), 섀시 진동(Chassis Vibration), 구조 변형률(Structural Strain)이 포함되어야 한다. 이러한 측정값은 통제되고 반복 가능한 조건(Controlled and Repeatable Conditions)에서 서로 다른 휠 구성을 비교하기 위한 기초를 제공한다.

시뮬레이션(Simulation)은 강체 동역학(Rigid-Body Dynamics), 다물체 차량 모델(Multibody Vehicle Model), 유연 접촉 모델(Compliant Contact Model)을 통해 충격 응답 분석(Impact-Response Analysis)을 지원할 수 있다. 강체 모델은 장애물 상호작용(Obstacle Interaction)에 대한 예비 추정값을 제공하며, 다물체 모델은 서스펜션 운동과 하중 이동(Load Transfer)을 표현한다. 유연 접촉 모델은 타이어 변형과 과도 접촉력(Transient Force)의 형성을 재현할 수 있다. 시뮬레이션 결과는 계측 장비를 활용한 장애물 통과 실험(Instrumented Obstacle Traversal Experiments)을 통해 검증해야 한다.

휠 직경 선정(Wheel Diameter Selection)은 장애물 접촉 기하학(Obstacle-Contact Geometry), 충격 하중(Impact Loading), 구조적 내구성(Structural Durability), 차량 안정성(Vehicle Stability) 사이의 균형을 유지해야 한다. 큰 휠은 일반적으로 고정된 장애물(Fixed Obstacle)을 통과할 때 더 완만한 기하학적 전환(Geometric Transition)을 제공하지만, 작은 휠은 접촉 조건의 급격한 변화를 경험할 수 있다. 그러나 실제 충격 성능(Impact Performance)은 타이어 구조(Tire Construction), 서스펜션, 차량 속도(Vehicle Speed), 적재하중 분포(Payload Distribution)를 포함하는 전체 기계 시스템(Complete Mechanical System)에 따라 결정된다.

휠 직경(Wheel Diameter)과 충격 응답(Impact Response)은 궁극적으로 지형 이동성 공학(Terrain Mobility Engineering)의 상호 연관된 요소를 구성한다. 적절한 휠은 장애물을 통과할 뿐만 아니라 차량과 탑재 장비에 전달되는 기계적 교란(Mechanical Disturbance)도 제한해야 한다. 따라서 효과적인 설계(Effective Design)는 기하학적 분석(Geometric Analysis), 동역학 모델링(Dynamic Modeling), 구조 평가(Structural Assessment), 실험적 검증(Experimental Validation)을 통합하여 대표적인 운용 환경(Representative Operating Environments) 전반에서 안전하고 신뢰할 수 있는 이동 성능(Mobility Performance)을 확보해야 한다.

## 05.06 Wheel Diameter and Rolling Resistance

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

구름 저항(Rolling Resistance)은 서로 다른 표면에서 운용되는 자율이동로봇(Autonomous Mobile Robot, AMR)의 에너지 효율(Energy Efficiency)과 이동 성능(Mobility Performance)에 영향을 미치는 기본적인 요소이다. 구름 저항은 휠이 구르는 동안 운동을 방해하는 힘을 의미하며, 타이어 변형(Tire Deformation), 지면 변형(Ground Deformation), 재료 내부의 히스테리시스(Internal Material Hysteresis), 접촉면(Contact Interface)에서 발생하는 기계적 상호작용(Mechanical Interaction)에 의해 발생한다. 휠 직경(Wheel Diameter)은 접촉 기하학(Contact Geometry), 장애물 상호작용(Obstacle Interaction), 차량 이동 중 발생하는 상대적인 변형을 변화시킴으로써 이러한 메커니즘에 영향을 미친다.

구름 저항(Rolling Resistance)과 휠 직경(Wheel Diameter)의 관계는 운용 표면(Operating Surface)에 크게 좌우된다. 단단하고 매끄러운 바닥(Rigid and Smooth Floor)에서는 저항이 주로 타이어 변형(Tire Deformation), 재료 히스테리시스(Material Hysteresis), 베어링 손실(Bearing Losses), 기계적 마찰(Mechanical Friction)과 관련된다. 변형 가능한 지형(Deformable Terrain)에서는 토양 다짐(Soil Compaction), 휠 침하(Wheel Sinkage), 지형 재료의 변위(Displacement of Terrain Material)로 인해 추가적인 저항이 발생한다. 따라서 휠 직경의 영향은 타이어 구조(Tire Construction)와 지면 특성(Ground Properties)을 고려하지 않고 독립적으로 평가할 수 없다.

구름 저항(Rolling Resistance)은 일반적으로 구름 저항 계수(Rolling Resistance Coefficient)와 휠에 작용하는 수직 하중(Normal Load)의 곱으로 표현된다. 이에 따른 힘은 Frr = Crr × N으로 나타낼 수 있으며, 여기서 Frr은 구름 저항, Crr은 구름 저항 계수, N은 수직력(Normal Force)을 의미한다. 이러한 단순화된 관계는 예비 공학 계산(Preliminary Engineering Calculation)에 유용하지만, 계수는 휠 치수(Wheel Dimensions), 타이어 특성(Tire Properties), 표면 조건(Surface Conditions), 운용 매개변수(Operating Parameters)에 따라 달라진다.

휠 직경(Wheel Diameter)은 휠과 표면 불규칙성(Surface Irregularities) 사이의 기하학적 관계(Geometric Relationship)를 변화시킴으로써 구름 저항에 영향을 미친다. 큰 휠(Large Wheel)은 일반적으로 작은 장애물(Small Obstacle), 표면 이음부(Surface Joint), 국부적인 높이 변화(Local Elevation)를 더 완만한 접촉 기하학(Contact Geometry)으로 통과한다. 이는 작은 표면 교란(Surface Disturbance)을 반복적으로 넘어가는 과정에서 발생하는 추가적인 저항을 감소시킬 수 있다. 작은 휠(Small Wheel)은 지형 특징(Terrain Features)이 상대적으로 더 크게 작용하므로 연속적인 이동을 유지하기 위해 더 큰 기계적 작용(Mechanical Effort)이 필요할 수 있다.

매끄러운 강체 표면(Smooth Rigid Surface)에서는 휠 직경을 증가시킨다고 해서 구름 저항이 반드시 비례적으로 감소하는 것은 아니다. 타이어 히스테리시스(Tire Hysteresis), 접촉 압력(Contact Pressure), 재료 구성(Material Composition), 베어링 마찰(Bearing Friction)이 저항 메커니즘을 지배할 수 있다. 타이어 구조와 하중 조건이 유사하게 유지된다면 큰 휠과 작은 휠 사이의 차이는 상대적으로 제한적일 수 있다. 따라서 공학적 평가에서는 기하학적 구름 효과(Geometric Rolling Effects)와 재료 관련 에너지 손실(Material-Related Energy Losses)을 구분해야 한다.

타이어 변형(Tire Deformation)은 구름 저항을 발생시키는 주요 메커니즘 중 하나이다. 휠이 회전하면 타이어는 지속적으로 접촉 영역(Contact Region)에 진입하고 이탈하면서 압축(Compression)과 복원(Recovery)을 반복한다. 고무(Rubber)와 기타 탄성중합체(Elastomeric Material)는 히스테리시스 특성을 가지므로 하중이 제거될 때 회복되는 에너지는 압축 과정에서 흡수한 에너지보다 작다. 이러한 에너지 차이가 저항을 발생시키며, 이를 극복하기 위해 구동계(Drivetrain)가 추가적인 에너지를 공급해야 한다.

휠 직경(Wheel Diameter)은 타이어의 변형 패턴(Deformation Pattern)과 접촉 기하학(Contact Geometry)에 영향을 미칠 수 있다. 큰 휠은 표면 불규칙성(Surface Irregularities)을 더 긴 기하학적 전환 구간(Geometric Transition)에 걸쳐 분산시켜 장애물 접촉 중 국부적인 변형(Localized Deformation)을 감소시킬 수 있다. 그러나 실제 변형은 타이어 폭(Tire Width), 공기압(Inflation Pressure), 고무 경도(Rubber Hardness), 구조적 구성(Structural Construction), 수직 하중(Normal Loading)에 따라 달라진다. 따라서 휠 직경만으로 타이어 관련 구름 저항을 예측하기는 어렵다.

변형 가능한 토양(Deformable Soil)에서는 구름 저항이 지형 변형(Terrain Deformation)과 휠 침하(Wheel Sinkage)와 밀접하게 관련된다. 휠이 전진하면 접촉 영역 아래의 토양을 압축하고 휠 앞쪽의 재료를 밀어낸다. 이러한 과정은 기계적 에너지를 소비하고 전진 운동에 저항하는 힘을 발생시킨다. 저항의 크기는 토양 강도(Soil Strength), 수분(Moisture), 밀도(Density), 휠 하중(Wheel Loading), 접촉 영역의 기하학적 형상(Geometry)에 따라 달라진다.

큰 휠(Large Wheel)은 유사한 운용 조건에서 압력 분포(Pressure Distribution)를 변화시키고 상대적인 침하 깊이(Relative Depth of Sinkage)를 감소시켜 토양 관련 구름 저항(Soil-Related Rolling Resistance)의 일부 성분을 줄일 수 있다. 큰 반경은 선행 접촉 영역(Leading Contact Region)에서 토양 변위(Soil Displacement)가 발생하는 기하학적 심각도도 감소시킬 수 있다. 그러나 이러한 장점은 모든 조건에서 보편적으로 나타나지 않는다. 휠 폭(Wheel Width), 수직 하중(Normal Load), 타이어 공기압(Tire Pressure), 토양의 기계적 특성(Soil Mechanical Properties)이 결과를 크게 변화시킬 수 있기 때문이다.

휠 침하(Wheel Sinkage)는 휠 직경과 구름 저항을 연결하는 중요한 중간 변수(Intermediate Variable)이다. 휠이 연약 지형(Soft Terrain)에 침하하면 유효 구름 기하학(Effective Rolling Geometry)이 변화하고 접촉 영역 주변에서 추가적인 토양 변형(Soil Deformation)이 발생한다. 침하가 깊어지면 토양 다짐(Soil Compaction)과 불도징 저항(Bulldozing Resistance)에 관련된 저항이 증가할 수 있다. 큰 휠은 상대적인 침하를 감소시킬 수 있지만, 실제 개선 효과는 적절한 지반역학 모델(Terramechanics Model)과 실험적 측정(Experimental Measurement)을 통해 평가해야 한다.

불도징 저항(Bulldozing Resistance)은 휠이 접촉 영역의 전방에서 토양이나 기타 변형 가능한 재료를 밀어낼 때 발생한다. 이러한 저항은 느슨한 토양(Loose Soil), 모래(Sand), 진흙(Mud)에서 특히 중요하다. 휠 직경은 밀려나는 재료 영역의 형상과 깊이에 영향을 미치며, 휠 폭은 토양 상호작용의 횡방향 범위(Lateral Extent)에 영향을 준다. 직경, 폭, 하중, 지형 강도(Terrain Strength)의 복합적인 영향이 통과 중 발생하는 전체 저항을 결정한다.

구름 저항과 휠 하중(Wheel Load) 사이의 관계도 고려해야 한다. 수직 하중(Normal Load)이 증가하면 일반적으로 타이어와 지지 지형(Supporting Terrain)의 변형이 증가하여 구름 저항이 커질 수 있다. 다륜 로봇(Multiwheel Robot)에서는 하중 분포(Load Distribution)가 전체 차량 저항에 대한 각 휠의 기여도를 결정한다. 휠 직경을 증가시키는 것만으로 과도한 휠 하중이나 불리한 적재하중 분포(Unfavorable Payload Distribution)를 자동으로 보상할 수는 없다.

휠 회전 속도(Wheel Rotational Speed)와 구름 저항은 유효 구름 반경(Effective Rolling Radius)을 통해 서로 관련된다. 이상적인 구름 조건(Ideal Rolling Conditions)에서 차량 선속도(Vehicle Linear Velocity)는 휠 각속도(Wheel Angular Velocity)에 유효 반경을 곱한 값과 같다. 따라서 큰 휠은 동일한 차량 속도를 유지하는 데 더 낮은 회전 속도를 필요로 한다. 이러한 관계는 모터 운전 조건(Motor Operating Conditions), 구동계 효율(Drivetrain Efficiency), 구름 저항을 극복하는 데 필요한 기계적 동력(Mechanical Power)에 영향을 미친다.

구름 저항에 의해 소비되는 동력(Rolling Resistance Power)은 구름 저항과 차량 속도의 곱으로 추정할 수 있다. 이에 따라 Prr = Frr × v로 표현되며, 여기서 Prr은 구름 저항 동력, v는 전진 속도(Forward Velocity)를 의미한다. 일정한 속도에서 구름 저항이 증가하면 구동계가 공급해야 하는 기계적 동력도 직접적으로 증가한다. 이러한 관계는 장거리 이동이나 지속적인 적재하중 조건에서 운용되는 실외 로봇(Outdoor Robot)에서 특히 중요하다.

구름 저항을 극복하는 데 필요한 토크(Required Torque)는 유효 휠 반경(Effective Wheel Radius)에 따라 달라진다. 개별 휠에서 발생하는 저항 토크(Resisting Torque)는 Trr = Frr × r로 근사할 수 있으며, 여기서 r은 유효 구름 반경을 의미한다. 따라서 큰 휠이 구름 저항을 감소시키더라도 반경이 더 크기 때문에 차축에서 요구되는 토크가 증가할 수 있다. 힘의 감소(Force Reduction)와 토크의 감소(Torque Reduction)는 동일한 설계 결과로 취급해서는 안 된다.

타이어 공기압(Tire Inflation Pressure)은 공기압 휠(Pneumatic Wheel)의 구름 저항에 영향을 미치는 또 다른 중요한 매개변수이다. 일반적으로 공기압이 낮으면 타이어 변형이 증가하고 강체 표면(Rigid Surface)에서 히스테리시스 손실(Hysteresis Losses)이 증가할 수 있다. 공기압이 높으면 변형을 줄일 수 있지만 접촉 압력(Contact Pressure)이 증가하고 불규칙한 지형에서 유연성(Compliance)이 감소할 수 있다. 따라서 적절한 공기압은 에너지 효율(Energy Efficiency), 접지력(Traction), 하중 용량(Load Capacity), 충격 흡수(Impact Absorption) 사이의 균형에 따라 결정해야 한다.

타이어 구조(Tire Construction)와 재료 특성(Material Properties)은 구름 중 기계적 에너지가 소산되는 방식을 결정한다. 공기압 타이어(Pneumatic Tire), 솔리드 고무 휠(Solid Rubber Wheel), 폴리우레탄 휠(Polyurethane Wheel), 폼 충전 타이어(Foam-Filled Tire)는 서로 다른 변형 및 히스테리시스 특성을 나타낸다. 큰 직경의 솔리드 휠은 유사한 하중 조건에서 운용되는 작은 공기압 타이어와 다른 구름 저항 특성을 보일 수 있다. 따라서 재료 선정(Material Selection)은 기하학적 설계(Geometric Design)와 통합적으로 이루어져야 한다.

트레드 패턴(Tread Pattern)도 지지 표면(Supporting Surface)과의 상호작용을 통해 구름 저항에 영향을 미친다. 깊거나 공격적인 트레드 패턴(Aggressive Tread Pattern)은 느슨한 지형에서 접지력을 향상시킬 수 있지만 매끄러운 바닥에서는 변형 손실(Deformation Losses)과 기계적 저항을 증가시킬 수 있다. 반대로 비교적 매끄러운 트레드 표면은 단단한 바닥에서 에너지 손실을 줄일 수 있지만 토양이나 자갈에서는 충분한 접지력을 제공하지 못할 수 있다. 따라서 휠 직경은 트레드 기하학(Tread Geometry) 및 지형 요구사항(Terrain Requirements)과 함께 선정해야 한다.

다륜 플랫폼(Multiwheel Platform)에서 전체 구름 저항(Total Rolling Resistance)은 모든 휠의 저항과 개별 하중 조건을 합산한 결과이다. 6륜 및 8륜 로봇(Six-Wheel and Eight-Wheel Robot)은 더 많은 접촉점을 통해 차량 질량을 분산시키지만, 휠이 추가되면 타이어 변형(Tire Deformation), 베어링 손실(Bearing Losses), 지면 상호작용(Ground Interaction)도 증가한다. 결과적인 저항은 휠 개수만이 아니라 하중 분포, 휠 정렬(Wheel Alignment), 구동계 구성(Drivetrain Configuration), 서스펜션 관절 운동(Suspension Articulation)에 따라 결정된다.

서스펜션 설계(Suspension Design)는 불균일한 지형에서 휠 하중이 변화하는 방식을 제어함으로써 구름 저항에 간접적인 영향을 미칠 수 있다. 지면 접촉을 지속적으로 유지하는 서스펜션 시스템은 과도한 하중 집중(Load Concentration)을 줄이고 불필요한 휠 미끄러짐(Wheel Slip)을 방지할 수 있다. 그러나 서스펜션 마찰(Suspension Friction), 관절 손실(Joint Losses), 동적 하중 이동(Dynamic Load Transfer)은 추가적인 기계적 손실(Mechanical Losses)을 발생시킬 수 있다. 따라서 휠 직경과 서스펜션 특성은 이동성 시스템(Mobility System)의 상호작용 요소로 평가해야 한다.

운용 속도(Operating Speed) 역시 관찰되는 구름 저항 특성을 변화시킨다. 속도가 증가하면 동적 타이어 변형(Dynamic Tire Deformation), 진동(Vibration), 표면 불규칙성과의 반복적인 상호작용으로 인해 에너지 소비가 증가할 수 있다. 따라서 실제 유효 저항(Effective Resistance)은 정지 상태나 저속 조건에서 측정한 값과 달라질 수 있다. 실제 임무에서 휠 직경을 평가할 때는 대표적인 속도 프로파일(Representative Speed Profile)을 적용해야 한다.

실용적인 공학적 평가(Practical Engineering Evaluation)에서는 동일한 차량 질량, 적재하중, 타이어 구조, 공기압, 지형 조건에서 후보 휠 직경(Candidate Wheel Diameters)을 비교해야 한다. 측정 항목에는 구름 저항력(Rolling Resistance Force), 모터 전류(Motor Current), 휠 회전 속도(Wheel Speed), 차량 속도(Vehicle Velocity), 침하 깊이(Sinkage Depth), 에너지 소비(Energy Consumption)가 포함되어야 한다. 단단한 바닥, 거친 포장도로(Rough Pavement), 자갈, 토양 및 기타 대표적인 표면에서 통제된 실험(Controlled Experiments)을 수행하면 휠 직경 변화가 실제 효율 개선을 발생시키는 운용 조건을 식별할 수 있다.

시뮬레이션 모델(Simulation Model)은 타이어 변형, 휠-지면 접촉 역학(Wheel-Ground Contact Mechanics), 토양 상호작용 모델(Soil Interaction Model)을 결합하여 구름 저항 예측(Rolling Resistance Prediction)을 지원할 수 있다. 강체 표면 모델(Rigid-Surface Model)은 재료 관련 손실(Material-Related Losses)을 추정하는 데 유용하며, 지반역학 모델(Terramechanics Model)은 침하, 토양 다짐, 불도징 저항을 표현한다. 단순화된 이론적 계수(Theoretical Coefficient)는 실제 타이어와 지형의 거동을 정확하게 나타내지 못할 수 있으므로 모델 매개변수(Model Parameters)는 물리적 시험(Physical Testing)을 통해 식별해야 한다.

휠 직경 선정(Wheel Diameter Selection)은 궁극적으로 구름 저항(Rolling Resistance), 장애물 극복(Obstacle Negotiation), 토크 요구사항(Torque Requirements), 차량 질량(Vehicle Mass), 에너지 효율(Energy Efficiency) 사이의 균형을 유지해야 한다. 큰 휠은 지형 관련 저항(Terrain-Related Resistance)을 줄이고 불규칙한 표면에서 이동성을 개선할 수 있지만, 증가한 질량, 회전 관성(Rotational Inertia), 차축 토크 요구사항(Axle Torque Requirements)이 상충하는 영향을 발생시킬 수 있다. 작은 휠은 매끄러운 산업용 바닥(Smooth Industrial Floor)에서 효율적으로 운용될 수 있지만 거친 실외 조건에는 적합하지 않을 수 있다.

휠 직경(Wheel Diameter)과 구름 저항(Rolling Resistance)은 독립적인 성능 매개변수가 아니라 서로 연결된 설계 변수(Design Variables)이다. 신뢰할 수 있는 이동성 공학(Reliable Mobility Engineering)을 위해서는 타이어 구조, 접촉 기하학(Contact Geometry), 수직 하중(Normal Loading), 지형 변형(Terrain Deformation), 구동계 특성(Drivetrain Characteristics), 운용 속도(Operating Speed)를 포함하는 전체 휠-지면 시스템(Wheel-Ground System)을 평가해야 한다. 대표적인 임무 조건(Representative Mission Conditions)에서 체계적으로 비교하는 과정은 접지력(Traction), 내구성(Durability), 장애물 통과 능력(Obstacle Traversal Capability)을 저하시키지 않으면서 에너지 소비를 최소화하는 휠 치수를 선정하기 위한 공학적 근거를 제공한다.

## 05.07 Wheel Diameter and Motor Speed Tradeoffs

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경(Wheel Diameter)은 차량 주행 속도(Vehicle Travel Speed), 휠 회전 속도(Wheel Rotational Speed), 모터 운전 조건(Motor Operating Conditions) 사이의 관계에 직접적인 영향을 미친다. 자율이동로봇(Autonomous Mobile Robot, AMR)에서 휠 직경을 선정하려면 최대 속도(Maximum Velocity), 가용 토크(Available Torque), 구동계 효율(Drivetrain Efficiency), 기계적 배치(Mechanical Packaging) 사이의 균형을 고려해야 한다. 큰 휠(Large Wheel)은 한 번 회전할 때 더 먼 거리를 이동하지만, 작은 휠(Small Wheel)은 동일한 거리를 이동하기 위해 더 많은 회전이 필요하다. 이러한 차이는 모터 속도와 토크 사이의 기본적인 상충관계(Tradeoffs)를 형성한다.

종방향 미끄러짐(Longitudinal Slip)이 없는 이상적인 구름 조건(Ideal Rolling Conditions)에서 차량 속도(Vehicle Velocity)는 휠 각속도(Wheel Angular Velocity)에 유효 구름 반경(Effective Rolling Radius)을 곱한 값과 같다. 이 관계는 v = ωr로 표현할 수 있으며, 여기서 v는 선속도(Linear Velocity), ω는 휠 각속도, r은 유효 구름 반경을 의미한다. 따라서 유효 반경이 비례적으로 증가한다고 가정하면 휠 직경을 두 배로 늘릴 경우 특정 차량 속도를 유지하는 데 필요한 휠 회전 속도는 절반으로 감소한다.

휠 회전 속도(Wheel Rotational Speed)는 일반적으로 분당 회전수(Revolutions Per Minute, RPM)로 표현하며, 차량 속도(Vehicle Velocity)는 초당 미터(Meters Per Second)로 나타낸다. 필요한 휠 회전 속도는 n = 60v/(2πr)로 계산할 수 있으며, 여기서 n은 분당 휠 회전수를 의미한다. 이 방정식은 휠 치수(Wheel Dimensions)를 모터 및 감속기 사양(Motor and Gearbox Specifications)과 일치시키기 위한 예비 기준을 제공하지만, 실제 유효 구름 반경은 하중 조건에 따라 공칭 반경(Nominal Radius)과 달라질 수 있다.

직경이 각각 200mm와 400mm인 두 휠이 동일한 차량 속도로 운용되는 경우를 고려할 수 있다. 이상적인 구름 조건에서 작은 휠은 큰 휠보다 두 배 빠르게 회전해야 한다. 차량 속도가 초당 2m일 때 두 휠의 회전 속도는 각각 약 191RPM과 95.5RPM이다. 이러한 차이는 모터 선정(Motor Selection), 감속기 감속비(Gearbox Reduction Ratio), 구동계 운전 효율(Drivetrain Operating Efficiency)에 영향을 미친다.

대부분의 이동로봇은 모터와 차축(Axle) 사이에 기어 감속(Gear Reduction)을 사용하므로 모터 회전 속도(Motor Speed)가 반드시 휠 회전 속도(Wheel Speed)와 일치하는 것은 아니다. 감속비(Gearbox Reduction Ratio)를 휠 회전 속도에 대한 모터 회전 속도의 비율로 정의하면 모터 회전 속도는 휠 회전 속도에 감속비를 곱한 값과 같다. 따라서 엔지니어는 모터가 요구되는 차량 속도를 달성할 수 있는지 판단할 때 휠 직경과 감속비를 함께 고려해야 한다.

일반적으로 감속비(Gearbox Reduction Ratio)를 높이면 주어진 모터 회전 속도에서 가용 휠 토크(Available Wheel Torque)가 증가하는 대신 휠 회전 속도는 감소한다. 반대로 감속비를 낮추면 휠 회전 속도를 높일 수 있지만 토크 증폭(Torque Multiplication)은 감소한다. 이러한 관계는 최대 차량 속도(Maximum Vehicle Velocity)와 등판 능력(Climbing Capability) 또는 가속 성능(Acceleration Capability) 사이의 설계 상충관계(Design Tradeoff)를 형성한다. 휠 직경은 차축 회전(Axle Rotation)과 선형 운동(Linear Motion) 사이의 변환 관계를 변화시켜 이러한 상충관계에 영향을 미친다.

특정한 접선 방향 구동력(Tangential Driving Force)을 발생시키기 위해 필요한 휠 토크(Wheel Torque)는 유효 구름 반경(Effective Rolling Radius)에 비례하여 증가한다. 이 관계는 T = Fr로 표현되며, 여기서 T는 휠 토크, F는 접선 방향 힘(Tangential Force)을 의미한다. 따라서 휠 반경을 두 배로 늘리면 동일한 구동력을 발생시키는 데 필요한 차축 토크(Axle Torque)도 두 배로 증가한다. 휠 직경은 토크와 속도 요구사항을 동시에 변화시키므로 이러한 효과는 휠 회전 속도의 감소와 함께 평가해야 한다.

이상적인 조건(Ideal Conditions)에서 동일한 접선 방향 힘(Tangential Force)과 차량 속도(Vehicle Velocity)가 요구된다면 휠 직경이 달라도 기계적 동력(Mechanical Power)은 동일하게 유지된다. 동력은 P = Tω = Fv로 표현할 수 있다. 큰 휠은 더 높은 토크와 더 낮은 각속도(Angular Velocity)를 요구하는 반면, 작은 휠은 더 낮은 토크와 더 높은 각속도를 요구한다. 그러나 실제 구동계 효율(Drivetrain Efficiency)은 모터와 감속기가 서로 다른 운전점(Operating Point)에서 작동하기 때문에 달라질 수 있다.

전기 모터(Electric Motor)는 회전 속도에 따라 달라지는 토크 및 효율 특성(Torque and Efficiency Characteristics)을 가진다. 저속에서는 전류(Current)에 의해 가용 토크(Available Torque)가 제한될 수 있으며, 고속에서는 전압(Voltage)이나 역기전력(Back Electromotive Force)에 의해 제한될 수 있다. 따라서 모터의 토크-속도 곡선(Torque-Speed Curve)을 검토하지 않고 휠 직경을 선정하면 가속 성능 부족(Inadequate Acceleration), 등판 능력 부족(Insufficient Climbing Capability), 지정된 최대 차량 속도에 도달하지 못하는 문제가 발생할 수 있다.

모터 효율 맵(Motor Efficiency Map)은 최대 속도(Maximum Speed)나 정격 토크(Rated Torque)만을 사용하는 것보다 휠 직경 선정에 더 종합적인 기준을 제공한다. 모터는 특정 회전 속도와 토크의 조합에서 효율적으로 작동할 수 있다. 휠 직경을 변경하면 감속기를 통해 요구되는 운전점(Operating Point)이 이동한다. 엔지니어는 에너지 소비(Energy Consumption)와 열 부하(Thermal Loading)를 최소화하기 위해 대표적인 운전 주기(Duty Cycle)를 모터 효율 맵과 비교해야 한다.

작은 휠(Small Wheel)은 특정 접선 방향 힘(Tangential Force)을 발생시키는 데 필요한 차축 토크(Axle Torque)를 감소시켜 소형 감속기(Compact Gearbox)와 구동 모듈(Drive Module)을 사용할 가능성을 높인다. 그러나 높은 회전 속도 요구사항으로 인해 차량 속도가 증가할 때 모터가 상대적으로 불리한 운전 영역(Operating Region)에서 작동할 수 있다. 구동계 구조와 운전 조건에 따라 베어링 손실(Bearing Losses), 감속기 마찰(Gearbox Friction), 진동(Vibration)도 중요한 요소가 될 수 있다.

큰 휠(Large Wheel)은 차축에서 요구되는 회전 속도를 감소시키므로 특정한 속도 관련 기계적 제약(Speed-Related Mechanical Constraints)을 완화할 수 있다. 그러나 더 높은 토크 요구사항으로 인해 더 큰 모터(Larger Motor), 더 강한 감속기(Stronger Gearbox), 더 높은 감속비(Higher Reduction Ratio)가 필요할 수 있다. 토크를 확보하기 위해 감속비를 높이면 큰 휠의 속도상 이점이 상쇄될 수 있으므로 모터, 감속기, 휠의 치수를 통합적으로 선정하는 과정(Coordinated Sizing)이 필수적이다.

가속 요구사항(Acceleration Requirements)은 정상상태 주행(Steady-State Travel) 이외의 추가적인 고려사항을 발생시킨다. 가속에 필요한 구동력(Driving Force)은 차량 질량(Vehicle Mass), 목표 가속도(Desired Acceleration), 구름 저항(Rolling Resistance), 지형 경사(Terrain Inclination)에 따라 결정된다. 휠 토크는 회전 관성(Rotational Inertia)과 구동계 손실(Drivetrain Losses)을 고려하면서 이러한 힘을 제공해야 한다. 큰 휠은 동일한 가속도를 달성하기 위해 더 높은 토크가 필요할 수 있지만, 전체 동적 응답(Dynamic Response)은 휠 질량과 구조에 따라 달라진다.

휠 회전 관성(Wheel Rotational Inertia)은 각속도(Angular Velocity)를 변화시키는 데 필요한 토크에 영향을 미친다. 큰 휠은 질량이 회전축(Rotation Axis)에서 더 멀리 분포하므로 회전 관성이 더 큰 경우가 많다. 이러한 추가 관성은 가속과 제동(Braking) 과정에서 과도 토크 요구사항(Transient Torque Requirements)을 증가시킬 수 있다. 그러나 경량 휠 구조(Lightweight Wheel Construction)와 재료 분포(Material Distribution)의 차이가 이러한 관계를 변화시킬 수 있으므로 직경만으로 동적 성능(Dynamic Performance)을 결정할 수는 없다.

감속기 선정(Gearbox Selection)에서는 연속 토크(Continuous Torque), 최대 토크(Peak Torque), 허용 입력 속도(Allowable Input Speed), 효율(Efficiency), 백래시(Backlash), 열적 한계(Thermal Limits)를 고려해야 한다. 높은 감속비(High Reduction Ratio)는 저속 견인 능력(Low-Speed Tractive Capability)을 향상시킬 수 있지만 최대 차량 속도를 제한할 수 있다. 낮은 감속비(Low Reduction Ratio)는 더 빠른 주행을 지원하는 대신 모터 토크 요구사항을 증가시킬 수 있다. 최적 감속비(Optimal Reduction Ratio)는 휠 직경과 전체 운용 범위(Operating Envelope)에 따라 결정된다.

휠 직경(Wheel Diameter)은 모터 제어 분해능(Motor Control Resolution)과 속도 추정(Speed Estimation)에도 영향을 미친다. 엔코더(Encoder)는 회전 위치(Rotational Position)나 회전 속도(Rotational Velocity)를 측정하며, 이를 유효 구름 반경(Effective Rolling Radius)을 이용해 선형 변위(Linear Displacement)로 변환해야 한다. 큰 휠은 한 번 회전할 때 이동하는 선형 거리가 더 길어지므로 엔코더 카운트(Encoder Count)가 일정할 때 거리 분해능(Distance Resolution)이 낮아질 수 있다. 작은 휠은 이론적으로 더 세밀한 변위 증분(Displacement Increment)을 제공하지만, 동일한 차량 속도에서 더 높은 펄스 처리 속도(Pulse-Processing Rate)가 필요하다.

휠 기반 오도메트리(Wheel-Based Odometry)의 정확도는 유효 구름 반경(Effective Rolling Radius), 휠 미끄러짐(Wheel Slip), 엔코더 분해능(Encoder Resolution), 보정(Calibration)에 따라 달라진다. 타이어 공기압(Tire Pressure), 적재하중(Payload), 표면 조건(Surface Conditions)의 변화는 유효 반경을 변화시키고 체계적인 거리 오차(Systematic Distance Errors)를 발생시킬 수 있다. 따라서 휠 직경 선정과 모터 속도 제어(Motor Speed Control)에는 하중이 작용한 타이어의 거동(Loaded Tire Behavior)과 대표적인 운용 조건을 고려하는 보정 절차(Calibration Procedures)가 수반되어야 한다.

차동 구동(Differential Drive) 및 스키드 조향(Skid Steering) 로봇에서는 휠 직경이 회전 주행(Turning) 중 필요한 회전 속도에 영향을 미친다. 서로 다른 측면의 휠은 원하는 요 각속도(Yaw Rate)를 발생시키기 위해 서로 다른 각속도(Angular Velocity)로 작동할 수 있다. 큰 휠은 동일한 휠 선속도(Linear Wheel Velocity)를 구현하는 데 더 낮은 각속도가 필요하지만, 작은 휠은 더 높은 회전 속도가 필요하다. 모터 제어기(Motor Controller)는 접지력(Traction)과 협조 운동(Coordinated Motion)을 유지하면서 이러한 차이를 수용해야 한다.

다륜 플랫폼(Multiwheel Platform)에서는 동일한 모터 명령(Motor Command)을 적용하더라도 유효 휠 반경(Effective Wheel Radius)이 서로 다르면 속도 불일치(Speed Mismatch)가 발생할 수 있다. 제조 공차(Manufacturing Tolerances), 타이어 마모(Tire Wear), 하중 차이(Loading Differences), 공기압 변화(Pressure Variations)는 서로 다른 구름 원주(Rolling Circumference)를 발생시킬 수 있다. 이러한 불일치는 특히 기계적으로 결합된 구동 구성(Mechanically Coupled Configuration)이나 스키드 조향 구성(Skid-Steer Configuration)에서 미끄러짐(Slip), 구동계 응력(Drivetrain Stress), 에너지 소비(Energy Consumption)를 증가시킬 수 있다.

지형 조건(Terrain Conditions)은 실제 모터 속도와 토크 요구사항을 이상적인 구름 운동(Ideal Rolling)의 예측값에서 벗어나게 만들 수 있다. 연약 토양(Soft Soil), 자갈(Gravel), 경사면(Slope), 장애물(Obstacle)은 구름 저항(Rolling Resistance), 미끄러짐(Slip), 변화하는 휠 하중(Wheel Loads)을 발생시킨다. 접지력(Traction)이 부족하면 휠이 빠르게 회전하더라도 차량 이동량은 이에 비례하여 증가하지 않을 수 있다. 따라서 모터 용량 선정(Motor Sizing)에서는 기하학적 속도 방정식(Geometric Speed Equations)에만 의존하지 않고 실제 지형 손실(Terrain Losses)을 포함해야 한다.

열적 성능(Thermal Performance)은 휠 직경과 모터 속도의 균형을 결정하는 또 다른 중요한 제약조건이다. 지속적인 고토크(High Torque) 운전은 모터 전류(Motor Current)와 저항 발열(Resistive Heating)을 증가시키며, 높은 회전 속도는 기계적 손실(Mechanical Losses)과 전자기적 손실(Electromagnetic Losses)을 증가시킬 수 있다. 적절한 운전점(Operating Point)은 모터 구조(Motor Construction), 냉각(Cooling), 감속기 효율(Gearbox Efficiency), 임무 지속 시간(Mission Duration)에 따라 달라진다. 연속 운전(Continuous Operation)은 검증된 열적 한계(Thermal Limits) 이내에서 유지되어야 한다.

실용적인 설계 절차(Practical Design Procedure)는 최대 차량 속도(Maximum Vehicle Speed), 가속도(Acceleration), 적재하중(Payload), 장애물 극복 능력(Obstacle Capability), 예상 지형 조건(Expected Terrain Conditions)을 정의하는 것에서 시작한다. 이후 후보 휠 직경(Candidate Wheel Diameters)을 필요한 휠 회전 속도와 토크 범위(Wheel Speed and Torque Ranges)로 변환한다. 이러한 요구사항을 충족하도록 감속비(Gear Ratio)와 모터 특성(Motor Characteristics)을 선정한 다음 효율(Efficiency), 열적 성능(Thermal Performance), 기계적 통합(Mechanical Integration)을 평가한다.

시뮬레이션(Simulation)과 실험적 시험(Experimental Testing)을 통해 대표적인 임무(Representative Missions) 전반에서 예측된 모터 운전점(Motor Operating Points)을 검증해야 한다. 측정 항목에는 휠 회전 속도(Wheel Rotational Speed), 모터 전류(Motor Current), 전달 토크(Delivered Torque), 차량 속도(Vehicle Velocity), 미끄러짐(Slip), 전력(Electrical Power), 부품 온도(Component Temperature)가 포함되어야 한다. 동일한 조건에서 서로 다른 휠 직경을 비교하면 속도 성능(Speed Capability)의 개선이 허용할 수 없는 토크, 효율 또는 내구성 저하(Torque, Efficiency, or Durability Penalties)를 초래하는지 확인할 수 있다.

휠 직경과 모터 속도의 상충관계(Wheel Diameter and Motor Speed Tradeoffs)는 궁극적으로 상호 연계된 구동계 최적화 문제(Coupled Drivetrain Optimization Problem)를 의미한다. 큰 휠은 낮은 회전 속도를 요구하지만 일반적으로 동일한 구동력(Driving Force)을 발생시키기 위해 더 높은 토크가 필요하며, 작은 휠은 그 반대의 관계를 가진다. 신뢰할 수 있는 공학 설계(Reliable Engineering Design)는 휠 기하학(Wheel Geometry), 모터 토크-속도 특성(Motor Torque-Speed Characteristics), 감속비(Gearbox Reduction), 지형 저항(Terrain Resistance), 임무 요구사항(Mission Requirements)을 통합하여 균형 잡힌 이동성 시스템(Balanced Mobility System)을 구축해야 한다.

## 05.08 Wheel Diameter Selection Charts and Examples

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 직경 선정 차트(Wheel Diameter Selection Charts)는 기하학적 주행 능력(Geometric Capability), 구동계 요구사항(Drivetrain Requirements), 지형 이동 성능(Terrain Mobility Performance)을 체계적으로 비교하는 방법을 제공한다. 엔지니어는 공칭 크기(Nominal Size)만으로 휠을 선정하는 대신 후보 휠 직경(Candidate Wheel Diameters)을 장애물 높이(Obstacle Height), 차량 속도(Vehicle Speed), 휠 하중(Wheel Loading), 구름 저항(Rolling Resistance), 기계적 배치 제약조건(Packaging Constraints)과 비교하여 평가할 수 있다. 이러한 비교는 상세 시뮬레이션(Detailed Simulation)과 물리적 시험(Physical Testing)에 앞서 실현 가능한 설계(Feasible Designs)를 식별하는 데 도움이 된다.

유용한 선정 차트(Selection Chart)는 수평축(Horizontal Axis)에 휠 직경을 배치하고 수직축(Vertical Axis)에 성능 변수(Performance Variable)를 배치한다. 개별 곡선(Curve)은 장애물 높이, 요구 차축 토크(Required Axle Torque), 휠 회전 속도(Wheel Rotational Speed), 추정 구름 저항(Estimated Rolling Resistance)을 나타낼 수 있다. 각 곡선은 명확하게 정의된 가정(Assumptions)에 따라 계산해야 한다. 차량 질량(Vehicle Mass), 타이어 구조(Tire Construction), 지형 조건(Terrain Conditions)이 일관되지 않으면 비교 결과가 잘못된 결론으로 이어질 수 있다.

장애물 높이와 휠 반경의 비율(Obstacle-Height-to-Wheel-Radius Ratio)은 예비 검토(Preliminary Screening)를 위한 실용적인 무차원 지표(Dimensionless Indicator)이다. 이 비율은 h/R로 표현할 수 있으며, 여기서 h는 장애물 높이(Obstacle Height), R은 휠 반경(Wheel Radius)을 의미한다. 비율이 작을수록 일반적으로 장애물 접촉 기하학(Obstacle-Contact Geometry)이 덜 불리하다는 것을 나타낸다. 그러나 이 비율은 접지력(Traction), 섀시 지상고(Chassis Clearance), 서스펜션 운동(Suspension Motion), 가용 구동 토크(Available Driving Torque)도 장애물 극복 능력에 영향을 미치므로 보편적인 주행 가능성 지표(Traversability Measure)는 아니다.

예를 들어 높이가 50mm인 단차(Step)에 대해 직경이 각각 200mm, 400mm, 500mm인 휠의 h/R 값은 0.50, 0.25, 0.20이다. 큰 휠은 동일한 단차를 더 유리한 기하학적 비율(Geometric Proportions)로 접촉한다. 이러한 값은 보장된 등판 한계(Guaranteed Climbing Limits)가 아니라 비교 지표(Comparative Indicators)를 제공한다. 실제 장애물 통과(Actual Traversal)에서는 타이어 유연성(Tire Compliance), 접촉 마찰(Contact Friction), 접근 속도(Approach Speed), 차량 구성(Vehicle Configuration)을 고려해야 한다.

휠 속도 선정 차트(Wheel-Speed Selection Charts)는 이상적인 구름 관계(Ideal Rolling Relationship)인 v = ωR을 기반으로 작성할 수 있다. 휠 속도를 분당 회전수(Revolutions Per Minute, RPM)로 표현하면 필요한 속도는 n = 60v/(πD)가 되며, 여기서 D는 휠 직경(Wheel Diameter)을 의미한다. 이 방정식을 이용하면 엔지니어는 휠 크기를 최대 차축 회전 속도(Maximum Axle Speed)와 비교할 수 있다. 또한 기하학적 선정(Geometric Selection)과 모터-감속기 운용 범위(Motor-Gearbox Operating Envelope)를 직접 연결하는 기준을 제공한다.

차량 속도가 초당 2m일 때 직경이 각각 200mm, 400mm, 500mm인 휠에 필요한 회전 속도는 약 191RPM, 95.5RPM, 76.4RPM이다. 이러한 값은 종방향 미끄러짐(Longitudinal Slip)이 없는 이상적인 구름 운동(Ideal Rolling)을 가정한다. 선정 차트는 목표 차량 속도 범위(Intended Vehicle Speed Range) 전반에 걸쳐 필요한 회전 속도를 표시할 수 있다. 이후 후보 휠(Candidate Wheels)을 감속기 출력 속도 한계(Gearbox Output-Speed Limits)와 모터 운전 특성(Motor Operating Characteristics)에 따라 검토할 수 있다.

토크 비교 차트(Torque Comparison Charts)는 요구 차축 토크(Required Axle Torque)와 가용 구동계 토크(Available Drivetrain Torque)를 구분해야 한다. 특정 접선 방향 구동력(Tangential Driving Force)에 대해 차축 토크는 T = FR로 근사할 수 있으며, 여기서 F는 요구 힘(Required Force), R은 유효 휠 반경(Effective Wheel Radius)을 의미한다. 직경이 증가하면 동일한 힘을 발생시키는 데 필요한 토크도 증가한다. 따라서 유용한 차트는 토크 요구량(Torque Demand)과 감속비(Gearbox Reduction) 및 효율 손실(Efficiency Losses)을 반영한 가용 토크를 함께 표시해야 한다.

한 휠에서 요구되는 접선 방향 구동력(Tangential Driving Force)이 500N인 경우를 고려할 수 있다. 직경이 각각 200mm, 400mm, 500mm인 휠의 이상적인 차축 토크 요구사항(Ideal Axle Torque Requirements)은 각각 50N·m, 100N·m, 125N·m이다. 이러한 값에는 회전 가속도(Rotational Acceleration), 장애물 접촉 효과(Obstacle-Contact Effects), 구동계 손실(Drivetrain Losses)이 포함되지 않는다. 이 사례는 모터와 감속기 용량(Motor and Gearbox Sizing)을 재검토하지 않고 직경만 증가시키면 토크 부족(Torque Deficiency)이 발생할 수 있음을 보여준다.

구름 저항 차트(Rolling-Resistance Charts)는 특히 실외 로봇(Outdoor Robots)에서 또 다른 비교 기준을 제공한다. 강체 표면(Rigid Surface)에서 저항은 타이어 구조(Tire Construction), 하중(Loading), 재료 히스테리시스(Material Hysteresis)에 크게 좌우된다. 변형 가능한 지형(Deformable Terrain)에서는 휠 직경이 침하(Sinkage), 토양 다짐(Soil Compaction), 불도징 저항(Bulldozing Resistance)에 영향을 미칠 수 있다. 따라서 모든 지형 등급(Terrain Classes)에 하나의 계수를 적용하기보다는 대표적인 표면(Representative Surfaces)별로 곡선을 작성해야 한다.

휠 하중 차트(Wheel-Loading Chart)는 후보 직경을 허용 타이어 하중(Allowable Tire Load), 접촉 변형(Contact Deformation), 구조적 하중 용량(Structural Capacity)과 연관시킬 수 있다. 다륜 로봇(Multiwheel Robots)에서는 지형 불규칙성(Terrain Irregularities)이 힘을 재분배하므로 휠당 공칭 하중(Nominal Load per Wheel)은 예비 추정값에 불과하다. 선정 차트에는 예상 최대 동적 휠 하중(Maximum Dynamic Wheel Loading)을 포함해야 한다. 이를 통해 정적 조건(Static Conditions)에서는 적합해 보이는 직경이 실제 운용 중 부품 한계(Component Limits)를 초과하는 상황을 방지할 수 있다.

지상고 차트(Ground-Clearance Charts)는 휠 직경과 관련된 기하학적 제약조건(Geometric Constraints)을 식별하는 데 도움이 된다. 섀시에 대한 차축 위치(Axle Location)가 고정되어 있다면 큰 휠은 가용 지상고(Available Clearance)를 증가시킬 수 있지만, 실제 지상고는 섀시 구조(Chassis Architecture)와 서스펜션 기하학(Suspension Geometry)에 따라 달라진다. 설계자는 서스펜션 전체 작동 범위(Suspension Travel)에서 차체 하부 지상고(Underbody Clearance), 접근각(Approach Angle), 이탈각(Departure Angle), 타이어 간섭(Tire Interference)을 평가해야 한다. 휠 직경만으로 장애물 통과 간극(Obstacle Clearance)이 결정되는 것은 아니다.

충격 응답 비교(Impact-Response Comparisons)는 측정하거나 시뮬레이션한 최대 섀시 가속도(Peak Chassis Acceleration)를 이용하여 통합할 수 있다. 후보 휠은 동일한 접근 속도(Approach Speed)와 장애물 기하학(Obstacle Geometry) 조건에서 시험해야 한다. 큰 직경은 장애물 접촉의 급격함을 줄일 수 있지만, 타이어 강성(Tire Stiffness), 서스펜션 감쇠(Suspension Damping), 차량 질량(Vehicle Mass)이 실제 가속도에 영향을 미친다. 충격 차트(Impact Charts)는 기하학적 효과(Geometric Effects)와 전체 시스템 동역학(Complete System Dynamics)을 구분할 때 가장 유용하다.

여러 제약조건(Constraints)을 실현 가능한 운용 영역(Feasible Operating Region)으로 통합하면 선정 차트(Selection Charts)의 정보 가치가 높아진다. 최소 장애물 극복 능력(Minimum Obstacle Capability)은 직경의 하한(Lower Diameter Boundary)을 설정할 수 있으며, 기계적 배치 치수(Packaging Dimensions)는 상한(Upper Boundary)을 설정할 수 있다. 모터 토크(Motor Torque), 최대 속도(Maximum Speed), 적재하중 용량(Payload Capacity), 열적 한계(Thermal Limits)는 허용 범위를 추가로 제한할 수 있다. 남은 구간은 상세 평가에 적합한 후보 직경을 나타낸다.

실내 창고 로봇(Indoor Warehouse Robot)의 경우 매끄러운 바닥(Smooth Floor)과 상대적으로 작은 표면 단차(Surface Discontinuities)로 인해 소형 휠(Compact Wheels)이 유리할 수 있다. 직경 200mm 휠을 사용하는 가상의 설계(Hypothetical Design)는 효율적인 기계적 배치(Efficient Packaging)와 적절한 차축 토크 요구사항(Moderate Axle Torque Requirements)을 달성할 수 있다. 그러나 바닥 이음부(Floor Joints), 문턱(Thresholds), 최대 주행 속도(Maximum Travel Speed)는 여전히 평가해야 한다. 이 사례는 지형 불규칙성이 제한적인 환경에서 큰 휠이 반드시 더 유리한 것은 아님을 보여준다.

실외 점검 로봇(Outdoor Inspection Robot)은 자갈(Gravel), 불균일한 포장도로(Uneven Pavement), 중간 수준의 장애물(Moderate Obstacles)을 통과하기 위해 더 큰 휠이 필요할 수 있다. 가상의 400mm 휠은 동일한 지형 특징(Terrain Feature)에 대해 200mm 휠보다 낮은 장애물 높이 비율(Obstacle-Height Ratio)을 제공한다. 그러나 직경이 커지면 특정 구동력(Driving Force)을 발생시키는 데 필요한 차축 토크(Axle Torque)도 증가한다. 최종 선택은 가용 모터 토크(Available Motor Torque), 서스펜션 스트로크(Suspension Travel), 예상 지형 저항(Expected Terrain Resistance)에 따라 달라진다.

고하중 실외 플랫폼(Heavy-Payload Outdoor Platform)에서는 상당한 수직 하중(Normal Loads)과 동적 하중 재분배(Dynamic Load Redistribution)를 고려하여 휠을 선정해야 한다. 가상의 500mm 휠은 기하학적 장애물 극복 능력(Geometric Obstacle Negotiation)을 개선할 수 있지만, 타이어 하중 등급(Tire Load Rating), 허브 강도(Hub Strength), 베어링 용량(Bearing Capacity), 구동계 토크(Drivetrain Torque)를 검증해야 한다. 직경을 증가시키더라도 적절한 휠 폭(Wheel Width), 구조 보강(Structural Reinforcement), 적합한 타이어 구조(Suitable Tire Construction)의 필요성이 사라지는 것은 아니다.

비교 설계 매트릭스(Comparative Design Matrix)는 여러 선정 차트의 결과를 통합할 수 있다. 각 후보 직경(Candidate Diameter)은 장애물 극복 능력(Obstacle Capability), 요구 토크(Required Torque), 최대 속도(Maximum Speed), 에너지 소비(Energy Consumption), 구조 하중(Structural Loading), 설치 제약조건(Installation Constraints)에 따라 평가할 수 있다. 성능값(Performance Values)은 정규화 방법(Normalization Method)이 명확하게 정의된 경우에만 정규화해야 한다. 이를 통해 측정 단위(Measurement Units)의 차이가 공학적 비교(Engineering Comparisons)를 왜곡하는 것을 방지할 수 있다.

가중 점수화 방법(Weighted Scoring Methods)은 여러 후보 직경이 필수 제약조건(Mandatory Constraints)을 충족할 때 예비 선정을 지원할 수 있다. 엔지니어는 이동성(Mobility), 효율(Efficiency), 내구성(Durability), 비용(Cost), 기계적 배치(Packaging)에 상대적인 중요도(Relative Importance)를 부여할 수 있다. 그러나 안전 필수 요구사항(Safety-Critical Requirements)과 엄격한 기계적 한계(Hard Mechanical Limits)는 점수로 상쇄할 수 있는 요소가 아니라 필수 합격 조건(Mandatory Acceptance Conditions)으로 유지해야 한다. 높은 종합 점수(Overall Score)가 부족한 토크나 구조적 하중 용량을 정당화할 수는 없다.

휠 선정 결과는 불확실한 운용 조건(Uncertain Operating Conditions)에 따라 달라지므로 민감도 분석(Sensitivity Analysis)이 필수적이다. 적재하중(Payload), 타이어 공기압(Tire Pressure), 지형 강도(Terrain Strength), 장애물 치수(Obstacle Dimensions)의 변화는 선호되는 직경(Preferred Diameter)을 바꿀 수 있다. 여러 현실적인 시나리오(Plausible Scenarios)를 평가하면 후보 휠이 공칭 조건(Nominal Conditions)을 벗어나더라도 적합한지 확인할 수 있다. 강건한 설계(Robust Design)는 예상 운용 범위(Expected Operating Envelope) 전반에서 충분한 성능 여유(Performance Margins)를 유지해야 한다.

선정 차트(Selection Charts)는 계산된 예측값(Calculated Predictions)과 실험적으로 검증된 측정값(Experimentally Validated Measurements)도 구분해야 한다. 해석 방정식(Analytical Equations)은 신속한 예비 검토(Rapid Screening)를 제공하며, 시뮬레이션(Simulation)은 더 복잡한 휠-지면 상호작용(Wheel-Ground Interactions)과 서스펜션 상호작용(Suspension Interactions)을 재현한다. 물리적 시험(Physical Testing)은 단순화된 모델이 누락할 수 있는 타이어 변형(Tire Deformation), 미끄러짐(Slip), 제조 공차(Manufacturing Tolerances), 과도 하중 이동(Transient Load Transfer)을 확인할 수 있다. 각 성능 곡선(Performance Curve)에 적용된 근거 수준(Evidence Level)은 식별할 수 있도록 유지해야 한다.

실용적인 검증 프로그램(Practical Validation Program)은 일관된 차량 하중(Consistent Vehicle Loading)과 운용 절차(Operating Procedures)를 적용한 통제 조건(Controlled Conditions)에서 후보 휠을 비교한다. 측정 항목에는 휠 회전 속도(Wheel Speed), 모터 전류(Motor Current), 차축 토크(Axle Torque), 장애물 통과 성공 여부(Obstacle Traversal Success), 섀시 가속도(Chassis Acceleration), 침하(Sinkage), 에너지 소비(Energy Consumption)가 포함될 수 있다. 반복 시험(Repeated Tests)은 결과의 신뢰도(Confidence)를 높이고 변동성(Variability)을 식별하는 데 도움이 된다. 이후 현장 시험(Field Trials)을 통해 대표적인 지형 조건(Representative Terrain Conditions)에서 성능을 확인해야 한다.

휠 직경 선정(Wheel Diameter Selection)은 단일 계산(Single Calculation)이 아니라 반복적인 공학 설계 과정(Iterative Engineering Process)으로 다루어야 한다. 초기 차트(Initial Charts)는 실현 가능한 치수(Feasible Dimensions)를 설정하고, 구동계 분석(Drivetrain Analysis)은 모터와 감속기 요구사항(Motor and Gearbox Requirements)을 식별하며, 기계적 통합(Mechanical Integration)은 설치 제약조건(Installation Constraints)을 결정한다. 이후 시뮬레이션과 시험을 통해 후보 범위(Candidate Range)를 정교화한다. 성능 요구사항(Performance Requirements)이 충족되지 않으면 휠 직경과 관련 하위 시스템 매개변수(Subsystem Parameters)를 함께 재검토해야 한다.

최종 선정(Final Selection)에서는 선택한 직경(Chosen Diameter), 유효 구름 반경(Effective Rolling Radius), 타이어 구조(Tire Construction), 예상 휠 하중(Expected Wheel Loads), 속도 범위(Speed Range), 토크 요구사항(Torque Requirements), 검증된 지형 주행 능력(Validated Terrain Capability)을 문서화해야 한다. 향후 설계 변경(Design Changes)을 일관되게 평가할 수 있도록 가정(Assumptions)과 운용 제한사항(Operating Limitations)도 결과에 포함해야 한다. 이러한 문서화(Documentation)는 이동성 요구사항(Mobility Requirements), 부품 선정(Component Selection), 실험적 근거(Experimental Evidence) 사이의 추적성(Traceability)을 지원한다.

휠 직경 선정 차트(Wheel Diameter Selection Charts)와 공학적 사례(Engineering Examples)는 궁극적으로 기하학적 관계(Geometric Relationships)를 실용적인 설계 의사결정(Practical Design Decisions)으로 전환한다. 그 가치는 장애물 접촉 기하학(Obstacle-Contact Geometry), 구름 저항(Rolling Resistance), 모터 속도(Motor Speed), 차축 토크(Axle Torque), 충격 응답(Impact Response), 구조적 제약조건(Structural Constraints)을 일관된 평가 체계(Evaluation Framework) 안에서 통합하는 데 있다. 선호되는 직경(Preferred Diameter)은 반드시 가장 큰 휠이 아니라 충분한 성능(Performance), 신뢰성(Reliability), 공학적 여유(Engineering Margins)를 확보하면서 임무 요구사항(Mission Requirements)을 충족하는 구성이다.
