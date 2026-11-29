**Volume 12. Terrain Conditions and Wheel Ground Mechanics**

# 03. Fundamental Wheel Ground Mechanics

## 03.01 Wheel Ground Contact Force and Moment

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

휠--지면 접촉 역학(Wheel--Ground Contact Mechanics)은 자율이동로봇(Autonomous Mobile Robot, AMR)이 다양한 지형 조건에서 운동을 생성하고, 적재하중(Payload)을 지지하며, 안정성(Stability)을 유지하는 원리를 이해하기 위한 물리적 기초를 제공한다. 모든 바퀴형 차량(Wheeled Vehicle)은 휠과 지지 표면 사이에서 힘(Force)과 모멘트(Moment)를 전달하는 접촉 상호작용(Contact Interaction)에 의존한다. 이러한 상호작용은 모터 토크(Motor Torque)가 유효한 이동, 과도한 슬립(Slip), 구조적 하중 또는 이동성(Mobility) 상실 중 어떤 결과를 발생시키는지를 결정한다.

접촉 계면(Contact Interface)은 휠 형상(Wheel Geometry), 타이어 재료(Tire Material), 표면 특성(Surface Characteristics), 수직하중(Vertical Load), 상대운동(Relative Motion)의 복합적인 영향을 받는다. 실제 운용 조건에서 휠은 완전히 고정된 하나의 점을 통해 지면과 상호작용하지 않는다. 대신 탄성변형(Elastic Deformation), 표면 거칠기(Surface Roughness), 국부적인 유연성(Local Compliance)에 의해 분포된 접촉 영역(Contact Region)이 형성된다. 그 결과 발생하는 힘 체계는 차량의 가속, 제동, 선회 또는 불규칙한 지형 통과에 따라 지속적으로 변화한다.

기본적인 접촉력(Contact Force)은 국부 좌표계(Local Coordinate System)에서 서로 직교하는 세 가지 성분으로 분해할 수 있다. 수직력(Normal Force)은 지지 표면에 수직으로 작용하고, 종방향 힘(Longitudinal Force)은 휠의 구름 방향을 따라 작용하며, 횡방향 힘(Lateral Force)은 휠의 폭 방향으로 작용한다. 이러한 성분은 차량 중량 지지, 추진력(Propulsion Force) 생성, 횡방향 변위(Lateral Displacement) 저항 및 다양한 지형 조건에서의 조향 명령(Steering Command) 대응 능력을 결정한다.

수직 접촉력(Normal Contact Force)은 지지 표면이 휠에 가하는 반력(Reaction Force)을 의미한다. 수평 지면에 정지한 차량에서는 각 휠에 작용하는 수직 반력의 합이 전체 중력하중(Gravitational Load)과 평형을 이룬다. 그러나 개별 휠 하중(Wheel Load)은 무게중심(Center of Gravity) 위치, 서스펜션 형상(Suspension Geometry), 섀시 강성(Chassis Stiffness), 지면 불규칙성(Ground Irregularity)에 따라 달라진다. 따라서 동일한 휠이라도 차량이 정지한 상태에서 서로 다른 접촉력을 받을 수 있다.

가속 또는 제동 중에는 종방향 하중이동(Longitudinal Load Transfer)이 전륜과 후륜에 작용하는 수직력을 변화시킨다. 이러한 하중 재분배(Load Redistribution)의 크기는 차량 질량(Vehicle Mass), 종방향 가속도(Longitudinal Acceleration), 무게중심 높이(Center of Gravity Height), 휠베이스(Wheelbase)에 따라 결정된다. 일반적으로 무게중심이 높을수록 동일한 가속도에서 하중이동이 증가한다. 이 현상은 각 휠의 마찰력 용량(Friction Force Capacity)이 순간적인 수직하중과 표면 상호작용 특성에 의존하기 때문에 가용 견인력(Available Traction)에 영향을 준다.

종방향 접촉력(Longitudinal Contact Force)은 구동 휠(Driven Wheel)이 차량을 전진 또는 후진시키도록 한다. 모터 토크(Motor Torque)는 타이어 원주 방향의 구동 경향을 생성하며, 지면 반력(Ground Reaction Force)은 실제 전달되는 힘을 결정한다. 단순화된 조건에서 가용 종방향 견인력(Available Longitudinal Traction)은 수직하중과 유효 마찰계수(Effective Friction Coefficient)의 곱으로 제한된다. 실제 타이어에서는 변형, 슬립, 온도 및 지형 조건이 힘 생성에 영향을 미치므로 더욱 복잡한 거동이 나타난다.

자유 구름 휠(Free-Rolling Wheel)은 구동 토크가 가해지지 않아도 종방향 저항(Longitudinal Resistance)을 받을 수 있다. 타이어 히스테리시스(Tire Hysteresis), 접촉 변형(Contact Deformation), 표면 불규칙성 및 지형 변위(Terrain Displacement)는 구름 운동 중 기계적 에너지를 소산시킨다. 이에 대응하는 구름저항력(Rolling Resistance Force)은 차량 운동을 방해하며 추진 동력 요구량에 직접 기여한다. 변형 가능한 지면에서는 토양 다짐(Soil Compaction), 휠 침하(Wheel Sinkage), 접촉 영역 주변 재료의 지속적인 이동으로 추가 저항이 발생한다.

횡방향 접촉력(Lateral Contact Force)은 휠에 조향 입력(Steering Input), 측면 하중(Side Loading), 경사면 횡방향 운동이 발생할 때 중요해진다. 일반적인 타이어에서는 접촉 패치(Contact Patch) 내부의 변형과 상대운동을 통해 횡방향 힘이 생성된다. 이 힘은 차량이 곡선 궤적(Curved Trajectory)을 따라 이동하고 측면 이동에 저항하도록 한다. 그 크기는 수직하중, 타이어 강성(Tire Stiffness), 표면 마찰(Surface Friction), 슬립각(Slip Angle), 종방향과 횡방향 힘 요구 사이의 상호작용에 따라 달라진다.

휠--지면 계면(Wheel--Ground Interface)은 회전운동(Rotational Motion)과 조향 거동(Steering Behavior)에 영향을 주는 모멘트도 전달한다. 구동 토크(Driving Torque)는 휠 축(Wheel Axle)을 중심으로 작용하며, 접촉력은 유효 모멘트 암(Effective Moment Arm)에 따라 반대 방향 또는 보조 방향의 모멘트를 생성한다. 구름저항(Rolling Resistance)은 접촉 변형과 관련된 저항 모멘트(Resisting Moment)를 발생시킨다. 특히 횡방향 힘이 접촉 패치에 비대칭적으로 분포하면 휠 방향에 영향을 주는 복원 모멘트(Aligning Moment)가 형성될 수 있다.

접촉 모멘트(Contact Moment)는 외부에서 가해지는 액추에이터 토크(Actuator Torque)와 구별해야 한다. 모터 토크는 구동계(Drivetrain)를 통해 휠로 전달되지만, 지면은 접촉 상태에 따라 반력과 모멘트를 생성한다. 단순화된 회전 모델(Rotational Model)에서 휠의 각가속도(Angular Acceleration)는 구동 토크, 종방향 접촉력에 의한 토크, 저항 모멘트 사이의 차이에 의해 결정된다. 이러한 관계는 모터 용량 선정(Motor Sizing), 휠 관성(Wheel Inertia), 견인 성능(Traction Capability), 가속 성능(Acceleration Performance)을 연결한다.

유효 접촉점(Effective Contact Point)은 분포된 접촉 응력(Contact Stress)의 합력 작용을 나타내는 공학적 추상화(Engineering Abstraction)이다. 이상적인 강체 평면(Rigid Plane) 위의 강체 휠(Rigid Wheel)은 접촉 영역을 기하학적으로 점 또는 좁은 선으로 근사할 수 있다. 실제 고무 타이어(Rubber Tire)는 불균일한 압력과 전단응력(Shear Stress)이 분포하는 유한한 접촉 패치를 형성한다. 이러한 분포 응력을 적분하면 차량 동역학(Vehicle Dynamics) 계산에 사용할 수 있는 등가 합력(Equivalent Resultant Force)과 모멘트를 얻을 수 있다.

구름 운동 중 수직 합력(Resultant Normal Force)의 작용 위치는 기하학적 휠 중심선(Geometric Wheel Centerline)에 대해 이동할 수 있다. 이러한 변위는 타이어 변형과 에너지 소산(Energy Dissipation)에 관련된 저항 모멘트를 생성한다. 이 효과는 연질 타이어(Soft Tire), 고중량 적재하중(Heavy Payload), 연속 운전하는 저속 산업용 로봇(Low-Speed Industrial Robot)에서 특히 중요하다. 따라서 엔지니어는 토크, 속도 및 접촉력 측정값을 해석할 때 기하학적 휠 반경(Geometric Wheel Radius), 하중 작용 반경(Loaded Radius), 유효 구름 반경(Effective Rolling Radius)을 구분해야 한다.

경사 지형(Inclined Terrain)에서는 수직 방향(Normal Direction)이 전역 수직축(Global Vertical Axis)과 일치하지 않으므로 휠 접촉 조건이 더욱 복잡해진다. 차량 중량은 경사면에 수직인 성분과 평행한 성분으로 분해할 수 있다. 수직 성분은 수직하중 형성에 기여하고, 평행 성분은 견인력으로 저항하거나 극복해야 하는 중력 성분(Gravitational Force Component)을 생성한다. 경사 방향의 변화는 지지 휠 사이의 하중 분포에도 영향을 준다.

불규칙한 지형(Uneven Terrain)에서는 여러 휠이 서로 다른 방향과 기계적 특성을 가진 표면에 동시에 접촉할 수 있다. 따라서 각 접촉 계면은 고유한 국부 수직 방향(Local Normal Direction)과 접선 방향(Tangential Direction)을 필요로 한다. 암석이나 불규칙한 포장을 통과하는 6륜 로봇(Six-Wheel Robot)은 서로 다른 접촉각(Contact Angle)에서 수직 지지력, 종방향 견인력, 횡방향 구속력을 동시에 받을 수 있다. 전체 섀시 힘과 모멘트를 계산하려면 이러한 힘을 공통 차량 좌표계(Vehicle Coordinate System)로 변환해야 한다.

정적 평형(Static Equilibrium)은 휠--지면 하중을 평가하기 위한 초기 분석 체계를 제공한다. 차량이 정지한 상태에서는 외력(External Force)의 벡터 합과 선택한 기준점에 대한 모멘트 합이 모두 0이어야 한다. 중력, 휠 반력, 적재하중 및 외부 교란(External Disturbance)이 이러한 평형에 기여한다. 접촉점이 여러 개인 차량에서는 추가적인 유연성 가정(Compliance Assumption)이 없으면 평형 방정식만으로 모든 휠 하중을 결정하지 못할 수 있다.

동적 평형(Dynamic Equilibrium)은 이러한 분석을 가속하거나 회전하는 차량으로 확장한다. 병진가속도(Translational Acceleration)는 뉴턴의 제2법칙(Newton\'s Second Law)에 따라 외력의 합력과 관계되며, 회전가속도(Rotational Acceleration)는 합성 외부 모멘트(Resultant External Moment)와 차량 관성(Vehicle Inertia)에 의해 결정된다. 따라서 휠 접촉력은 운동 가능 여부뿐 아니라 섀시의 동적 응답(Dynamic Response)도 결정한다. 정확한 모델링에는 일관된 좌표계, 힘 방향, 관성 정의 및 부호 규약(Sign Convention)이 필요하다.

실용적인 휠--지면 모델(Wheel--Ground Model)은 점착(Adhesion)과 미끄럼(Sliding)의 차이도 고려해야 한다. 접촉 영역이 가용 마찰 용량(Friction Capacity) 내에 대부분 유지되면 전체적인 미끄럼 없이 접선력(Tangential Force)을 전달할 수 있다. 요구되는 힘이 해당 용량을 초과하면 상당한 슬립이 발생하며 힘 생성은 미끄럼 조건에 의존하게 된다. 유연한 타이어(Compliant Tire)에서는 하나의 접촉 패치 안에 국부적인 점착과 미끄럼이 공존할 수 있으므로 전이가 반드시 급격하게 발생하지는 않는다.

종방향 접촉력과 횡방향 접촉력은 동일한 물리적 계면에 의존하므로 서로 결합되어 있다. 상당한 구동력 또는 제동력(Braking Force)을 생성하는 휠은 횡방향 운동에 저항할 수 있는 잔여 용량이 감소할 수 있다. 이러한 상호작용은 일반적으로 마찰원(Friction Circle) 또는 마찰타원(Friction Ellipse) 근사 모델로 표현한다. 이 모델은 초기 이동성 계산에 유용하지만 정확도는 타이어 구조, 지형 특성, 운용 조건 및 실험적 보정(Experimental Calibration)에 따라 달라진다.

자율이동로봇에서 휠--지면 힘 분석은 구동계 구조(Drivetrain Architecture)와 제어 전략(Control Strategy)에 직접적인 영향을 준다. 차동구동 플랫폼(Differential-Drive Platform)은 종방향 힘의 차이를 제어하여 선회 모멘트(Turning Moment)를 생성한다. 조향구동 플랫폼(Steer-Drive Platform)은 휠 방향과 견인력을 이용하여 원하는 평면 운동(Planar Motion)을 구현한다. 스키드 조향 차량(Skid-Steer Vehicle)은 선회 중 추가적인 횡방향 지면 변형 또는 미끄럼이 필요하므로 저항, 타이어 마모(Tire Wear), 구조적 하중이 증가할 수 있다.

강체 산업용 휠(Rigid Industrial Wheel)의 기계적 거동은 공기압 타이어(Pneumatic Tire)나 높은 유연성을 가진 오프로드 타이어(Off-Road Tire)와 상당히 다르다. 강체 휠은 변형이 상대적으로 작으며 불규칙한 표면에서 급격한 접촉하중(Contact Load)을 전달할 수 있다. 유연한 타이어는 더 넓은 접촉 영역에 압력을 분산시키고 충격 강도를 줄일 수 있지만 변형에 따른 추가 에너지 손실이 발생한다. 적절한 접촉 모델(Contact Model)은 모든 휠에 동일한 힘 거동을 가정하기보다 이러한 차이를 반영해야 한다.

접촉력 추정(Contact Force Estimation)은 해석 모델(Analytical Model), 수치 시뮬레이션(Numerical Simulation), 실험 측정(Experimental Measurement)을 통해 수행할 수 있다. 해석적 접근법은 초기 공학 계산에 적합한 단순화된 관계를 제공한다. 다물체 시뮬레이션(Multibody Simulation)은 복잡한 차량 운동에서 개별 휠의 힘과 모멘트를 평가할 수 있다. 실험 방법은 휠 토크 측정, 서스펜션 변위(Suspension Displacement), 관성 센싱(Inertial Sensing), 힘 변환기(Force Transducer), 차량 가속도 데이터를 결합하여 실제 운용 하중을 추정할 수 있다.

측정 불확실성(Measurement Uncertainty)은 휠--지면 접촉력을 직접 측정하기보다 간접적으로 추정하는 경우가 많기 때문에 특히 중요하다. 구동계 손실(Drivetrain Loss), 휠 가속도 및 기계적 저항(Mechanical Resistance)이 존재하면 모터 전류(Motor Current)만으로 지면 견인력을 유일하게 결정할 수 없다. 마찬가지로 전체 차량 질량을 휠 개수로 나누는 방법만으로 수직 휠 하중을 정확히 추정하기 어려울 수 있다. 신뢰할 수 있는 검증(Validation)에는 보정된 센서(Calibrated Sensor), 적절한 동역학 모델(Dynamic Model), 명확하게 정의된 운용 조건이 필요하다.

일관된 공학적 표현(Engineering Representation)은 각 휠에 접촉 위치(Contact Position), 표면 법선(Surface Normal), 수직하중, 접선력, 인가 토크(Applied Torque), 결과 접촉 모멘트를 연결해야 한다. 이러한 물리량은 차량 질량 특성(Mass Properties), 휠 형상, 지형 분류(Terrain Classification), 운용 상태(Operating State)와 함께 평가되어야 한다. 이와 같은 표현은 서로 다른 휠 구성(Wheel Configuration)의 비교를 지원하고 이동성 시뮬레이션(Mobility Simulation), 구동계 용량 선정, 지형 성능 평가(Terrain Performance Assessment)에 추적 가능한 입력 데이터를 제공한다.

휠--지면 역학(Wheel--Ground Mechanics)의 근본적인 목적은 차량 하중(Vehicle Loading), 액추에이터 입력(Actuator Input), 표면 반력(Surface Reaction), 결과 운동(Resulting Motion) 사이에 물리적으로 일관된 관계를 확립하는 것이다. 이러한 기초는 접촉압력(Contact Pressure), 구름저항, 마찰(Friction), 휠 슬립(Wheel Slip), 변형 가능한 지형과의 상호작용(Deformable Terrain Interaction)에 대한 후속 분석을 가능하게 한다. 각 휠에서 힘과 모멘트가 발생하는 원리를 이해하면 엔지니어는 더욱 예측 가능한 견인력, 안정성, 효율성 및 지형 적응성(Terrain Adaptability)을 갖춘 이동로봇을 개발할 수 있다.

## 03.02 Normal Load and Contact Pressure

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

수직하중(Normal Load)은 휠--지면 접촉 계면(Wheel--Ground Contact Interface)을 통해 지지 지형에 수직으로 전달되는 힘을 의미한다. 이는 차량 중량(Vehicle Weight)이 개별 휠에 어떻게 분배되는지를 결정하며, 견인력(Traction), 구름저항(Rolling Resistance), 지형 변형(Terrain Deformation)의 기계적 조건을 형성한다. 접촉압력(Contact Pressure)은 이러한 수직력이 유효 접촉면적(Effective Contact Area)에 어떻게 분포하는지를 나타낸다. 두 물리량은 함께 하중 지지 능력(Load-Bearing Capability)과 이동 성능(Mobility Performance)을 결정한다.

수평 지면에 정지한 차량에서는 수직 접촉력(Vertical Contact Force)의 합이 전체 중력하중(Gravitational Load)과 같다. 그러나 개별 휠 하중(Wheel Load)은 반드시 동일하지 않으며, 무게중심(Center of Gravity), 휠 배치(Wheel Arrangement), 서스펜션 특성(Suspension Characteristics), 섀시 강성(Chassis Stiffness)에 따라 달라진다. 4륜 또는 6륜 로봇은 특히 비대칭 적재하중(Asymmetrical Payload)을 운반하거나 불규칙한 지형(Uneven Terrain)에 정지한 경우 휠 반력(Wheel Reaction) 사이에 상당한 차이가 발생할 수 있다.

각 휠의 정적 수직하중(Static Normal Load)은 힘과 모멘트 평형 방정식(Force and Moment Equilibrium Equations)을 이용하여 추정할 수 있다. 차량 질량(Vehicle Mass), 중력가속도(Gravitational Acceleration), 휠베이스(Wheelbase), 윤거(Track Width), 무게중심 좌표(Center-of-Gravity Coordinates)가 기본 입력값을 제공한다. 정적으로 부정정인 다륜 구조(Statically Indeterminate Multiwheel Arrangement)에서는 평형 방정식만으로 모든 접촉 반력을 결정하기 어렵다. 현실적인 하중 추정을 위해서는 서스펜션 유연성(Suspension Compliance), 타이어 강성(Tire Stiffness), 섀시 변형(Chassis Deformation), 접촉 형상(Contact Geometry)도 고려해야 한다.

동적 운용 조건(Dynamic Operating Conditions)은 수직하중을 지속적으로 변화시킨다. 가속 시에는 하중이 후륜으로 이동하고, 제동 시에는 일반적으로 전륜의 하중이 증가한다. 선회(Cornering) 중에는 내측 휠과 외측 휠 사이에 횡방향 하중이동(Lateral Load Transfer)이 발생한다. 이러한 변화의 크기는 차량 가속도(Vehicle Acceleration), 무게중심 높이(Center-of-Gravity Height), 휠베이스, 윤거, 서스펜션 형상(Suspension Geometry), 동적 유연성(Dynamic Compliance)에 따라 결정된다. 이러한 변동은 가용 견인력(Available Traction)과 차량 안정성(Vehicle Stability)에 직접적인 영향을 준다.

경사 지형(Inclined Terrain)에서는 중력을 지지 표면에 수직인 성분과 평행한 성분으로 분해해야 한다. 수직 성분은 휠 하중에 기여하고, 평행 성분은 견인력 또는 제동력(Braking Force)으로 균형을 유지해야 하는 힘을 생성한다. 종방향 경사(Longitudinal Slope)는 전륜과 후륜 사이의 하중 분포를 변화시키며, 횡경사(Cross Slope)는 좌측과 우측 휠 사이의 하중을 재분배한다. 불규칙한 지형에서는 서로 다른 국부 접촉 방향(Local Contact Orientation)에 의해 추가적인 하중 변화가 발생한다.

접촉압력(Contact Pressure)은 휠--지면 접촉 영역(Wheel--Ground Contact Region) 내부에서 단위면적당 작용하는 국부 수직력(Local Normal Force)으로 정의된다. 전체 수직하중과 달리 접촉압력은 계면에서 기계적 응력(Mechanical Stress)이 공간적으로 집중되는 정도를 나타낸다. 평균 접촉압력(Average Contact Pressure)은 수직하중을 접촉면적으로 나누어 근사할 수 있지만 실제 압력 분포(Pressure Distribution)는 일반적으로 불균일하다. 국부 압력 피크(Local Pressure Peak)는 타이어 구조(Tire Construction), 휠 형상(Wheel Geometry), 공기압(Inflation Pressure), 표면 강성(Surface Stiffness), 변형(Deformation)에 따라 달라진다.

접촉 패치(Contact Patch)는 타이어 또는 휠이 지지 표면과 물리적으로 상호작용하는 영역이다. 그 크기는 휠 직경(Wheel Diameter), 타이어 폭(Tire Width), 수직하중(Vertical Loading), 재료 유연성(Material Compliance), 지형 특성(Terrain Properties)에 따라 결정된다. 공기압 타이어(Pneumatic Tire)는 일반적으로 하중이 증가하거나 공기압이 감소하면 접촉 패치가 커진다. 솔리드 휠(Solid Wheel)은 상대적으로 작은 접촉 영역과 높은 국부 압력을 나타내는 경우가 많지만, 실제 거동은 고무 경도(Rubber Hardness)와 구조 설계(Structural Design)에 크게 의존한다.

실제 운용 조건에서 접촉 패치 형상(Contact Patch Geometry)은 완전한 직사각형이나 타원형인 경우가 드물다. 트레드 패턴(Tread Pattern), 카커스 강성(Carcass Stiffness), 타이어 곡률(Tire Curvature), 국부 표면 불규칙성(Local Surface Irregularity)은 복잡한 접촉 경계(Contact Boundary)를 형성한다. 가속, 제동 또는 조향 중에는 압력과 전단응력(Shear Stress)의 분포가 동적으로 변화한다. 따라서 특히 비대칭 하중(Asymmetric Loading)에서는 접촉 패치의 기하학적 중심(Geometric Center)과 수직 합력(Resultant Normal Force)의 작용 위치가 일치하지 않을 수 있다.

수직하중과 접촉면적 사이의 관계는 많은 실제 타이어 시스템에서 비선형적(Nonlinear)이다. 수직하중이 증가하면 일반적으로 접촉 영역이 확대되지만, 확대되는 비율은 타이어 강성 및 구조에 따라 달라진다. 단단한 표면 위의 강체 휠(Rigid Wheel)은 접촉면적 증가가 상대적으로 제한적일 수 있지만, 유연한 타이어(Compliant Tire)는 상당한 변형을 나타낼 수 있다. 따라서 정확한 예측을 위해서는 모든 하중 조건에서 일정한 압력을 가정하기보다 적절한 구성 모델(Constitutive Model)을 사용해야 한다.

공기압 타이어의 내부 공기압(Tire Inflation Pressure)은 접촉 역학(Contact Mechanics)에 큰 영향을 미친다. 낮은 공기압은 일반적으로 타이어 변형과 접촉면적을 증가시켜 변형 가능한 지형(Deformable Terrain)에서 평균 지면압력(Average Ground Pressure)을 감소시킬 수 있다. 그러나 과도한 처짐(Excessive Deflection)은 구름저항, 열 발생(Heat Generation), 사이드월 응력(Sidewall Stress), 타이어 손상 위험을 증가시킬 수 있다. 높은 공기압은 구조적 지지력을 개선하고 일부 변형 손실을 줄일 수 있지만 국부 지면하중을 증가시키고 유연성을 감소시킬 수 있다.

강체 산업용 바닥(Rigid Industrial Floor)에서 접촉압력은 휠 마모(Wheel Wear), 바닥 손상(Floor Damage), 진동 전달(Vibration Transmission), 구름 성능(Rolling Performance)에 영향을 준다. 폭이 좁거나 단단한 휠에서 집중하중(Concentrated Loading)이 발생하면 특히 바닥 이음부(Joint), 균열(Crack), 매립 장애물(Embedded Obstacle) 주변에 높은 국부 응력이 발생할 수 있다. 따라서 고중량 산업용 로봇(Heavy Industrial Robot)은 타이어 내구성(Tire Durability)과 허용 바닥하중(Allowable Floor Loading)을 모두 평가해야 한다. 공칭 바닥하중 등급(Nominal Floor Load Rating)만으로는 국부 접촉응력이나 집중하중의 영향을 충분히 설명하지 못할 수 있다.

변형 가능한 지형에서는 접촉압력이 침하(Sinkage) 및 지지력(Bearing Capacity)과 밀접하게 관련된다. 작용 압력이 지형의 지지 능력을 초과하여 상당한 변형이 발생하면 휠이 표면 내부로 침투한다. 이는 주행저항(Motion Resistance)을 증가시키고 유효 지상고(Effective Ground Clearance)를 감소시킬 수 있다. 넓은 타이어 또는 큰 접촉면적은 적절한 조건에서 부상 성능(Flotation)을 개선할 수 있지만, 토양 강도(Soil Strength), 트레드 상호작용(Tread Interaction), 휠 직경, 슬립(Slip)도 이동성에 영향을 준다.

토양 지지 접촉(Soil-Supported Contact)은 지지 재료가 압축(Compression), 전단변형(Shear Deformation), 잠재적인 파괴(Failure)를 겪기 때문에 강체 바닥 접촉(Rigid-Floor Contact)과 다르다. 휠이 지형에 침하하면서 변화하는 접촉 영역을 통해 압력이 분포한다. 수직 반력(Normal Reaction)은 토양 특성(Soil Properties), 침투 깊이(Penetration Depth), 휠 형상 및 하중 이력(Loading History)에 따라 달라진다. 단순한 탄성 접촉 근사(Elastic Contact Approximation)로 관찰된 거동을 충분히 표현할 수 없는 경우에는 지형역학 모델(Terramechanics Model)이 필요하다.

다륜 로봇(Multiwheel Robot)은 휠 하중이 섀시와 서스펜션을 통한 기계적 결합(Mechanical Coupling)에 의존하므로 추가적인 복잡성을 가진다. 불규칙한 지형을 통과하는 6륜 플랫폼(Six-Wheel Platform)은 일시적으로 소수의 휠에 상당한 하중을 전달할 수 있다. 수직하중이 감소한 휠은 모터가 정상적으로 작동하더라도 유효 견인력을 잃을 수 있다. 반대로 하중이 집중된 휠에서는 접촉압력, 구조적 응력(Structural Stress), 구름저항이 증가할 수 있다.

서스펜션 시스템(Suspension System)은 휠이 지형의 불규칙성을 따라 움직이면서 접촉을 유지하도록 하여 수직하중 분포에 영향을 준다. 독립현가장치(Independent Suspension), 관절형 보기(Articulated Bogie), 워킹빔 메커니즘(Walking-Beam Mechanism)은 서로 다른 기계적 경로를 통해 힘을 재분배할 수 있다. 그 효과는 스프링 강성(Spring Stiffness), 감쇠(Damping), 링크 형상(Linkage Geometry), 가용 스트로크(Available Travel)에 따라 달라진다. 따라서 서스펜션 설계에서는 평균 하중 분포와 장애물 통과 중 발생하는 과도 접촉력 피크(Transient Contact-Force Peak)를 모두 고려해야 한다.

과도 수직하중(Transient Normal Load)은 휠이 단차(Step), 포트홀(Pothole), 암석(Rock), 급격한 표면 전이(Surface Transition)를 만날 때 발생한다. 접촉 계면이 제한된 거리와 시간 안에서 움직이는 구성요소를 감속시켜야 하므로 충격력(Impact Force)은 정적 휠 하중을 상당히 초과할 수 있다. 타이어 유연성과 서스펜션 감쇠는 최대 하중(Peak Load)을 감소시킬 수 있지만, 결과적인 힘은 통과 속도(Traversal Speed), 유효 질량(Effective Mass), 장애물 형상(Obstacle Geometry), 구조 강성(Structural Stiffness)에 따라 달라진다.

수직하중 변화는 가용 견인력에도 영향을 준다. 단순화된 쿨롱 마찰 모델(Coulomb Friction Model)에서는 최대 접선력(Maximum Tangential Force)이 수직하중에 비례한다. 그러나 실제 타이어의 마찰계수(Friction Coefficient)는 하중, 온도, 슬립 및 표면 상태에 따라 달라질 수 있다. 따라서 수직하중 증가가 항상 유효 견인력의 비례적인 향상으로 이어지는 것은 아니다. 이러한 하중 민감도(Load Sensitivity)는 독립 구동 휠(Independently Driven Wheel) 사이에 추진 토크(Propulsion Torque)를 분배할 때 특히 중요하다.

접촉압력 측정(Contact Pressure Measurement)은 압력 감응 필름(Pressure-Sensitive Film), 계측 시험 표면(Instrumented Test Surface), 특수 타이어 시험 시스템(Specialized Tire Testing System), 보정된 힘 측정 장치(Calibrated Force Measurement Device)를 사용하여 수행할 수 있다. 압력 분포를 직접 측정하는 것은 전체 휠 하중을 측정하는 것보다 어렵다. 로드셀(Load Cell)은 합력(Resultant Force)을 정량화할 수 있으며, 압력 매핑 시스템(Pressure Mapping System)은 공간적 변화를 보여준다. 이러한 측정값을 결합하면 해석적 접촉 모델과 수치 시뮬레이션 결과의 검증을 지원할 수 있다.

수치 모델링 접근법(Numerical Modeling Approach)은 단순화된 등가 접촉 표현(Equivalent-Contact Representation)부터 상세한 유한요소해석(Finite Element Analysis)까지 다양하다. 축소차수 모델(Reduced-Order Model)은 초기 휠 용량 선정(Wheel Sizing), 하중 분포 계산(Load Distribution Calculation), 실시간 차량 시뮬레이션(Real-Time Vehicle Simulation)에 적합하다. 유한요소법(Finite Element Method)은 복잡한 타이어 변형, 재료 특성(Material Properties), 접촉응력 분포(Contact Stress Distribution)를 표현할 수 있다. 모델 선택은 요구 정확도(Required Accuracy), 계산 자원(Computational Resources), 신뢰할 수 있는 재료 매개변수(Material Parameter)의 확보 가능성을 반영해야 한다.

공학 계산(Engineering Calculation)에서는 공칭 수직하중(Nominal Normal Load), 최대 예상 동적하중(Maximum Expected Dynamic Load), 평균 접촉압력(Average Contact Pressure), 최대 국부 압력(Peak Local Pressure)을 구분해야 한다. 이러한 물리량은 서로 다른 설계 고려사항을 나타내므로 동일하게 취급해서는 안 된다. 공칭 하중은 초기 용량 선정에 활용되고, 동적하중은 구조적 안전여유(Structural Safety Margin)에 영향을 주며, 평균 압력은 지형 상호작용(Terrain Interaction)을 평가하는 데 사용된다. 최대 압력은 국부 재료 응력(Local Material Stress)과 표면 손상(Surface Damage)을 평가하는 데 도움이 된다.

신뢰할 수 있는 검증 절차(Validation Procedure)는 다양한 적재하중 구성(Payload Configuration), 타이어 공기압(Tire Pressure), 지형 조건(Terrain Condition), 운용 속도(Operating Speed)를 조사해야 한다. 측정에는 정적 휠 하중(Static Wheel Load), 동적 하중 재분배(Dynamic Load Redistribution), 접촉 형상(Contact Geometry), 가능한 경우 대표적인 압력 분포(Representative Pressure Distribution)가 포함되어야 한다. 시험 결과(Test Result)는 명확하게 문서화된 불확실성(Uncertainty)과 함께 모델 예측(Model Prediction)과 비교해야 한다. 이러한 접근법은 단순화된 가정(Simplified Assumption)이 부정확하거나 안전하지 않게 되는 조건을 식별하는 데 도움이 된다.

수직하중과 접촉압력은 휠 선정(Wheel Selection), 서스펜션 설계(Suspension Design), 견인력 제어(Traction Control), 구조 평가(Structural Assessment), 지형 통과 가능성 예측(Terrain Traversability Prediction)에 필수적인 입력값을 제공한다. 두 물리량을 함께 평가하면 차량 질량 분포(Vehicle Mass Distribution)와 지지 표면의 기계적 거동(Mechanical Behavior)을 연결할 수 있다. 하중 집중(Load Concentration)을 제어하고 효과적인 휠 접촉(Effective Wheel Contact)을 유지함으로써 엔지니어는 이동 신뢰성(Mobility Reliability)을 향상시키고 과도한 지형 변형을 줄이며 자율이동로봇의 더욱 안전한 운용 한계(Safe Operating Limits)를 설정할 수 있다.

## 03.03 Rolling Resistance and Contact Deformation

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

구름저항(Rolling Resistance)은 휠의 운동을 방해하고 자율이동로봇(Autonomous Mobile Robot, AMR)이 지지 표면을 따라 이동하는 데 필요한 에너지를 증가시키는 기본적인 기계적 현상이다. 이는 변형(Deformation), 재료 내부 손실(Internal Material Losses), 휠과 지형 사이의 상호작용(Wheel--Terrain Interaction)에서 발생한다. 공기저항(Aerodynamic Drag)과 달리 구름저항은 매우 낮은 속도에서도 상당한 영향을 미칠 수 있다. 그 크기는 휠 구조(Wheel Construction), 수직하중(Normal Load), 접촉 형상(Contact Geometry), 표면 특성(Surface Properties), 운용 조건(Operating Conditions)에 따라 달라진다.

휠이 표면 위를 구를 때 접촉 영역(Contact Region)은 진행 방향의 앞쪽 가장자리(Leading Edge)에서 지속적으로 형성되고 뒤쪽 가장자리(Trailing Edge)에서 사라진다. 이 과정에서 휠 재료는 반복적인 압축(Compression), 굽힘(Bending), 복원(Recovery)을 경험한다. 변형과 복원이 완전 탄성(Perfectly Elastic)이라면 전체 주기에서 발생하는 순에너지 손실(Net Energy Loss)은 무시할 수 있을 정도로 작다. 그러나 실제 재료는 히스테리시스(Hysteresis)를 나타내므로 기계적 에너지의 일부가 열로 소산되어 전진 운동에 저항하는 힘을 생성한다.

접촉 변형(Contact Deformation)은 구르는 휠 아래의 수직압력 분포(Normal Pressure Distribution)를 변화시킨다. 변형 가능한 타이어(Deformable Tire)에서는 접촉 패치(Contact Patch)의 앞쪽과 뒤쪽 사이에 압력 비대칭(Pressure Asymmetry)이 발생할 수 있다. 수직 합성 반력(Resultant Normal Reaction)은 휠 중심에 대해 전방으로 이동하여 구름 운동을 방해하는 모멘트(Moment)를 생성할 수 있다. 이러한 저항 모멘트(Resisting Moment)는 구름저항의 기계적 원리를 설명하며 분포 접촉응력(Distributed Contact Stress)을 운동 유지에 필요한 토크(Torque)와 연결한다.

단순화된 구름저항 모델(Rolling Resistance Model)은 저항력을 수직하중과 구름저항계수(Rolling Resistance Coefficient)의 곱으로 표현한다. 이 계수는 무차원(Dimensionless)이며 특정 운용 조건에서 휠과 표면 특성이 결합된 영향을 나타낸다. 대응하는 저항 토크(Resisting Torque)는 저항력에 유효 휠 반경(Effective Wheel Radius)을 곱하여 근사할 수 있다. 이러한 관계는 초기 구동계 용량 선정(Drivetrain Sizing)과 에너지 계산(Energy Calculation)을 지원한다.

구름저항계수는 보편적인 상수(Universal Constant)로 취급해서는 안 된다. 이 값은 타이어 재료(Tire Material), 공기압(Inflation Pressure), 온도(Temperature), 구름 속도(Rolling Speed), 표면 거칠기(Surface Roughness), 수직하중(Vertical Loading)에 따라 달라진다. 동일한 치수의 휠이라도 구조나 운용 환경이 달라지면 서로 다른 저항을 나타낼 수 있다. 따라서 공학 계산에서는 모든 지형 등급(Terrain Class)에 하나의 공칭값(Nominal Value)을 적용하기보다 실험적으로 뒷받침된 계수 또는 검증된 모델(Validated Model)을 사용해야 한다.

휠 변형(Wheel Deformation)은 재료 강성(Material Stiffness)과 구조적 구성(Structural Construction)에 크게 의존한다. 솔리드 고무 휠(Solid Rubber Wheel)은 일반적으로 동일한 하중 조건에서 유연성이 높은 공기압 타이어(Pneumatic Tire)보다 변형이 작지만, 실제 저항은 고무 배합(Rubber Formulation)과 접촉 형상에 따라 달라진다. 폴리우레탄 휠(Polyurethane Wheel)은 매끄러운 산업용 바닥(Industrial Floor)에서 상대적으로 낮은 구름저항을 제공할 수 있다. 그러나 유연성이 감소하면 이음부, 균열 또는 불규칙한 표면을 통과할 때 진동 전달(Vibration Transmission)과 충격하중(Impact Loading)이 증가할 수 있다.

공기압 타이어는 내부 공기압(Internal Air Pressure)과 카커스(Carcass), 트레드(Tread), 사이드월(Sidewall)의 구조적 변형을 통해 수직하중을 분산시킨다. 낮은 공기압은 일반적으로 타이어 처짐(Tire Deflection)과 접촉면적(Contact Area)을 증가시켜 연약지형(Soft Terrain)에서 부상 성능(Flotation)을 개선할 수 있다. 강체 표면(Rigid Surface)에서는 과도한 처짐이 히스테리시스 손실(Hysteresis Losses)과 구름저항을 증가시키는 경우가 많다. 높은 공기압은 적절한 범위에서 변형 손실을 줄일 수 있지만 유연성을 감소시키고 국부 접촉하중(Localized Contact Loading)을 증가시킬 수도 있다.

수직하중과 구름저항 사이의 관계는 제한된 운용 범위에서 비례 관계(Proportional Relationship)로 근사하는 경우가 많다. 그러나 하중이 증가하면 타이어 변형과 재료 거동(Material Behavior)에 의해 비선형 효과(Nonlinear Effects)가 발생할 수 있다. 과도한 하중은 상당한 접촉 변형, 온도 상승, 재료 열화(Material Degradation)의 가속을 초래할 수 있다. 고중량 적재형 이동로봇(Heavy-Payload Mobile Robot)의 경우 구름저항 측정은 공칭 적재하중(Nominal Payload)과 최대 허용 적재하중(Maximum Permitted Loading Configuration)을 모두 포함해야 한다.

휠 직경(Wheel Diameter)은 접촉 곡률(Contact Curvature)과 변형 형상(Deformation Geometry)을 통해 구름저항에 영향을 준다. 큰 휠은 일반적으로 동일한 표면 불규칙성을 통과할 때 휠 반경에 대한 상대적인 기하학적 교란(Geometric Disturbance)이 작다. 또한 특정 변형 저항과 장애물 관련 저항 성분(Obstacle-Related Resistance Component)을 감소시킬 수 있다. 그러나 타이어 구조, 휠 질량(Wheel Mass), 공기압, 접촉 특성이 이러한 기하학적 이점을 상쇄할 수 있으므로 큰 직경이 반드시 전체 저항 감소를 보장하는 것은 아니다.

휠 폭(Wheel Width)은 접촉압력(Contact Pressure)의 형상과 분포에 영향을 준다. 넓은 타이어(Wide Tire)는 수직하중을 더 넓은 영역에 분산시켜 지지력이 약한 지형(Weak Terrain)에서 침하(Sinkage)와 토양 변형(Soil Deformation)을 감소시킬 수 있다. 강체 표면에서는 내부 재료 변형과 접촉 형상이 여전히 중요하므로 폭 증가가 반드시 구름저항을 감소시키지는 않는다. 최적 휠 폭(Optimal Wheel Width)은 지형 강도(Terrain Strength), 타이어 강성(Tire Stiffness), 조향 요구사항(Steering Requirements), 적재하중 분포(Payload Distribution), 에너지 효율 목표(Energy Efficiency Objectives)에 따라 결정된다.

강체 바닥(Rigid Floor)에서의 구름저항은 변형 가능한 지형(Deformable Terrain)에서의 저항과 다르다. 매끄러운 콘크리트(Concrete) 또는 강철 표면(Steel Surface)에서는 타이어 변형과 재료 히스테리시스가 에너지 손실을 지배하는 경우가 많다. 모래(Sand), 토양(Soil), 느슨한 자갈(Loose Gravel)에서는 지지 지형 자체도 변형되면서 기계적 에너지를 소비한다. 토양 다짐(Soil Compaction), 재료 변위(Material Displacement), 휠 침하(Wheel Sinkage)는 강체 표면용 타이어 계수만으로 정확하게 표현하기 어려운 추가 저항 메커니즘(Resistance Mechanism)을 발생시킨다.

지형 변형(Terrain Deformation)은 휠이 전진하는 동안 지속적으로 극복해야 하는 함몰부(Depression) 또는 바퀴자국(Rut)을 형성할 수 있다. 휠은 접촉 영역 앞쪽의 재료를 밀어내는 동시에 지지 지면을 압축한다. 이 과정은 토양 다짐과 변위에 관련된 저항을 생성한다. 그 크기는 토양 강도(Soil Strength), 함수율(Moisture Content), 휠 형상(Wheel Geometry), 수직하중, 침투 깊이(Penetration Depth)에 따라 달라지므로 연약지형 저항(Soft-Terrain Resistance)은 조건 의존성이 매우 높다.

구름저항은 종방향 슬립(Longitudinal Slip) 및 견인력 한계(Traction Limitation)와 구별해야 한다. 휠은 거의 순수 구름 운동(Pure Rolling Motion)을 유지하면서도 구름저항을 경험할 수 있다. 슬립은 타이어와 지면 사이의 추가적인 상대운동(Relative Motion)을 발생시키며 추가 에너지 손실을 유발할 수 있다. 변형 가능한 지형에서는 슬립이 토양 교란(Soil Disturbance)과 침하를 증가시킬 수도 있다. 이러한 메커니즘을 분리하는 것은 추진 효율(Propulsion Efficiency)을 평가하고 휠 토크 측정값을 해석하는 데 필수적이다.

구름저항을 극복하는 데 필요한 에너지는 주행거리(Travel Distance)와 직접적인 관계가 있다. 저항력이 거의 일정한 조건에서 기계적 일(Mechanical Work)은 저항력과 이동거리의 곱과 같다. 추진 동력(Propulsion Power)은 저항력과 차량 속도(Vehicle Speed)의 곱이다. 따라서 비교적 작은 구름저항도 장거리 임무(Long-Distance Mission)에서는 상당한 에너지 요구량(Energy Demand)을 발생시킬 수 있으며, 특히 대규모 시설이나 실외 환경에서 연속 운용되는 고중량 산업용 로봇(Heavy Industrial Robot)에서 중요하다.

구름저항은 경사저항(Slope Resistance), 가속 요구량(Acceleration Requirement), 구동계 손실(Drivetrain Losses)과도 상호작용한다. 추진 시스템(Propulsion System)은 차량의 종방향 요구 힘(Longitudinal Force Demand)을 모두 극복할 수 있는 충분한 휠 토크(Wheel Torque)를 제공해야 한다. 오르막 경사(Uphill Slope)에서는 중력저항(Gravitational Resistance)이 구름저항에 추가되며, 내리막 주행(Downhill Motion)에서는 필요한 구동 토크가 감소하거나 제동이 필요할 수 있다. 따라서 정확한 모터 용량 선정(Motor Sizing)은 전체 차량 힘 평형(Vehicle Force Balance) 내에서 구름저항을 평가해야 한다.

다륜 플랫폼(Multiwheel Platform)에서 전체 구름저항은 개별 휠의 하중과 접촉 조건에 따라 달라진다. 6륜 로봇(Six-Wheel Robot)은 적재하중 배치(Payload Placement), 서스펜션 형상(Suspension Geometry), 지형 불규칙성(Terrain Irregularity)에 의해 서로 다른 수직력을 경험할 수 있다. 서로 다른 표면에서 작동하는 휠은 구름저항계수도 다를 수 있다. 각 휠에서 추정한 저항 성분을 합산하면 모든 접촉 조건이 동일하다고 가정하는 것보다 현실적인 차량 수준 예측(Vehicle-Level Prediction)을 얻을 수 있다.

서스펜션 시스템(Suspension System)은 휠 하중과 접촉 연속성(Contact Continuity)을 제어함으로써 구름저항에 간접적인 영향을 준다. 적절한 유연성(Compliance)은 휠이 과도한 충격이나 접촉 손실 없이 지형 변화를 따라가도록 한다. 그러나 서스펜션 운동(Suspension Motion)은 감쇠(Damping)와 기계적 마찰(Mechanical Friction)을 통해 추가적인 에너지 소산(Energy Dissipation)을 발생시킨다. 전체 이동 효율(Mobility Efficiency)을 평가하고 서로 다른 섀시 구조(Chassis Architecture)를 비교할 때 이러한 손실은 타이어 구름저항과 구분해야 한다.

온도(Temperature)는 고무 및 유사 재료의 점탄성 특성(Viscoelastic Properties)이 운용 중 변화하기 때문에 구름저항에 영향을 준다. 반복적인 변형은 열을 발생시키며, 이는 강성(Stiffness)과 히스테리시스 거동(Hysteresis Behavior)을 변화시킨다. 주변 온도(Ambient Temperature), 운용 속도(Operating Speed), 타이어 구조, 하중은 결과적인 열 상태(Thermal State)를 결정한다. 따라서 시동 직후 수행한 저항 측정값은 장시간 운용 후 열적으로 안정화된 조건(Thermally Stabilized Conditions)에서 얻은 측정값과 다를 수 있다.

구름저항 시험(Rolling Resistance Testing)은 계측 구름 플랫폼(Instrumented Rolling Platform), 제어된 견인 시험(Controlled Towing Experiment), 차량 수준 추진 측정(Vehicle-Level Propulsion Measurement)을 이용하여 수행할 수 있다. 저속 견인 시험(Low-Speed Towing Test)은 가속도와 기타 외력이 최소화된 조건에서 전체 운동저항(Motion Resistance)을 추정할 수 있다. 휠 토크와 회전속도(Rotational Speed) 측정은 추가 정보를 제공하지만 구동계 마찰(Drivetrain Friction)과 베어링 손실(Bearing Losses)을 고려해야 한다. 반복 가능한 시험(Repeatable Testing)을 위해서는 타이어 상태, 표면 준비 상태(Surface Preparation), 하중 조건을 통제해야 한다.

코스트다운 시험(Coast-Down Testing)은 추진 토크가 제거된 후 차량의 감속(Deceleration)을 관찰하여 저항을 추정하는 또 다른 방법이다. 측정된 감속은 구름저항, 공기저항(Aerodynamic Drag), 구동계 손실, 기타 기계적 영향의 복합적인 결과를 반영한다. 저속에서는 공기역학적 영향(Aerodynamic Effects)이 상대적으로 작을 수 있지만 자동으로 무시해서는 안 된다. 이러한 기여 요소를 모델 기반으로 분리(Model-Based Separation)하면 추정된 구름저항 매개변수(Rolling Resistance Parameter)의 신뢰성을 향상시킬 수 있다.

수치 모델(Numerical Model)은 서로 다른 복잡도 수준에서 구름저항을 표현한다. 단순화된 차량 모델(Simplified Vehicle Model)은 초기 설계와 임무 에너지 추정(Mission Energy Estimation)에 적합한 경험적 저항계수(Empirical Resistance Coefficient)를 사용한다. 더 상세한 타이어 모델(Tire Model)은 변형, 압력 분포, 재료 히스테리시스를 고려한다. 유한요소법(Finite Element Method)은 국부 접촉응력(Local Contact Stress)과 구조 변형(Structural Deformation)을 분석할 수 있으며, 지형역학 모델(Terramechanics Model)은 변형 가능한 지면과 토양 변위에서 발생하는 저항을 설명한다.

공학적 검증(Engineering Validation)은 대표적인 지형 등급(Terrain Class), 휠 하중(Wheel Load), 타이어 공기압(Tire Pressure), 속도(Speed), 온도 조건 전반에서 구름저항을 조사해야 한다. 시험 결과(Test Result)에는 측정 방법(Measurement Method), 표면 상태(Surface Condition), 불확실성(Uncertainty), 적용 가능한 운용 범위(Applicable Operating Range)를 문서화해야 한다. 해석적 예측(Analytical Prediction)과 측정된 추진 요구량(Measured Propulsion Demand)을 비교하면 누락된 저항 메커니즘을 식별하는 데 도움이 된다. 이러한 근거는 휠 선정(Wheel Selection), 구동계 용량 선정(Drivetrain Sizing), 현실적인 임무 에너지 예측을 지원한다.

구름저항과 접촉 변형은 휠 설계(Wheel Design)를 이동 효율(Mobility Efficiency), 열적 거동(Thermal Behavior), 지형 상호작용(Terrain Interaction), 부품 내구성(Component Durability)과 직접적으로 연결한다. 두 요소를 함께 분석하면 동일한 로봇이 표면 및 적재하중 조건에 따라 서로 다른 에너지 소비(Energy Consumption)를 나타내는 이유를 설명할 수 있다. 적절한 휠 형상, 재료, 공기압 조건(Inflation Conditions), 서스펜션 특성(Suspension Characteristics)을 선정함으로써 엔지니어는 견인력(Traction), 안정성(Stability), 신뢰할 수 있는 지형 통과 성능(Terrain Traversal)을 유지하면서 불필요한 저항을 줄일 수 있다.

## 03.04 Static and Dynamic Friction

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

정지마찰(Static Friction)과 동마찰(Dynamic Friction)은 추진(Propulsion), 제동(Braking), 조향(Steering) 과정에서 휠과 지지 표면 사이에 힘이 전달되는 방식을 결정한다. 정지마찰은 접촉 표면 사이에 거시적인 상대 미끄럼(Macroscopic Relative Sliding)이 발생하지 않을 때 작용하며, 동마찰은 미끄럼이 발생할 때 작용한다. 두 메커니즘 모두 가용 접선력(Available Tangential Force)을 결정하고 차량 안정성(Vehicle Stability)에 영향을 준다. 그 거동은 수직하중(Normal Load), 재료 특성(Material Properties), 표면 상태(Surface Condition), 온도(Temperature), 상대운동(Relative Motion)에 따라 달라진다.

정지마찰은 구동 휠(Driven Wheel)이 지면에 대해 지속적으로 미끄러지지 않으면서 추진력을 생성하도록 한다. 모터 토크(Motor Torque)는 접촉 계면(Contact Interface)에 접선력 요구량(Tangential Force Demand)을 발생시키며, 지지 표면은 가용 마찰 한계(Available Friction Limit) 내에서 이에 대응하는 반력(Reaction Force)을 제공한다. 단순화된 쿨롱 마찰 모델(Coulomb Friction Model)에서는 최대 정지마찰력(Maximum Static Friction Force)이 수직하중과 정지마찰계수(Static Friction Coefficient)의 곱과 같다. 실제 접촉 거동은 타이어 변형(Tire Deformation)과 국부 미세슬립(Local Microslip)으로 인해 더욱 복잡할 수 있다.

정지마찰계수는 전체적인 미끄럼(Gross Sliding)이 시작되기 전 접선력과 수직력 사이의 한계 비율(Limiting Ratio)을 나타낸다. 이는 독립적으로 생성되는 힘이 아니며, 휠이 지면에 접촉할 때마다 항상 작용하는 일정한 저항력도 아니다. 실제 정지마찰력은 가용 한계에 도달할 때까지 기계적 평형(Mechanical Equilibrium) 또는 가속 요구조건(Acceleration Requirements)을 충족하도록 조정된다. 이러한 구분은 견인력 여유(Traction Reserve)를 추정하고 모터 토크를 해석할 때 필수적이다.

동마찰은 흔히 운동마찰(Kinetic Friction)이라고도 하며, 접촉 표면 사이에 상당한 상대 미끄럼(Relative Sliding)이 발생할 때 중요해진다. 단순화된 모델에서는 미끄럼 저항(Sliding Resistance)을 수직하중과 운동마찰계수(Kinetic Friction Coefficient)의 곱으로 표현한다. 일반적인 재료 조합(Material Pair)에서는 운동마찰계수가 정지마찰계수보다 낮은 경우가 많지만 이러한 관계가 보편적인 것은 아니다. 고무(Rubber), 오염된 표면(Contaminated Surface), 변형 가능한 지형(Deformable Terrain)에서는 더욱 복잡한 마찰 거동이 나타날 수 있다.

정지마찰에서 동마찰로의 전이(Transition)는 휠 가속(Wheel Acceleration), 비상제동(Emergency Braking), 급격한 조향 동작(Sudden Steering Maneuver)에서 중요하다. 요구 접선력(Demanded Tangential Force)이 가용 정지마찰 용량(Available Static Friction Capacity)을 초과하면 전체적인 미끄럼이 발생할 수 있으며 차량 운동의 예측 가능성이 감소한다. 이러한 전이는 전체 접촉 영역(Contact Region)에서 동시에 발생하기보다 타이어 접촉 패치(Contact Patch) 내부에서 점진적으로 진행될 수 있다. 따라서 일반적인 구름 운동(Rolling Motion)에서도 국부 점착(Local Adhesion)과 미끄럼이 공존할 수 있다.

수직하중은 마찰력 용량(Friction Force Capacity)에 큰 영향을 주지만 실제 타이어 견인력(Practical Tire Traction)이 반드시 비례적으로 증가하는 것은 아니다. 고전적인 쿨롱 근사(Classical Coulomb Approximation)는 마찰계수가 하중과 무관하게 일정하다고 가정한다. 실제 타이어는 수직력(Vertical Force)에 따라 접촉압력(Contact Pressure), 변형, 온도, 응력 분포(Stress Distribution)가 변화하므로 하중 민감도(Load Sensitivity)를 나타낸다. 따라서 견인력 제어(Traction Control)에서는 수직하중 변화와 유효 마찰 특성(Effective Friction Characteristics)의 변화를 모두 고려해야 한다.

표면 재료(Surface Material)는 마찰 생성에 관여하는 기계적 상호작용(Mechanical Interaction)을 결정한다. 건조한 포장도로(Dry Pavement) 위의 고무는 점착(Adhesion)과 변형 관련 메커니즘(Deformation-Related Mechanisms)을 통해 상당한 접선력을 생성할 수 있다. 광택 처리된 산업용 바닥(Polished Industrial Floor) 위의 경질 휠(Hard Wheel)은 접촉 유연성(Contact Compliance)과 표면 거칠기(Surface Roughness)가 감소하기 때문에 다른 거동을 나타낼 수 있다. 느슨한 자갈(Loose Gravel), 토양(Soil), 모래(Sand)에서는 입자 이동(Particle Movement)과 전단저항(Shear Resistance)이 추가되므로 단순한 강체 표면 마찰 가정(Rigid-Surface Friction Assumption)을 넘어서는 모델이 필요하다.

표면 오염(Surface Contamination)은 가용 마찰력을 크게 변화시킬 수 있다. 물(Water), 기름(Oil), 먼지(Dust), 진흙(Mud), 느슨한 잔해(Loose Debris)는 유효 접촉 조건(Effective Contact Conditions)을 변화시키며 윤활층(Lubrication Layer) 또는 약한 중간층(Weak Intermediate Layer)을 형성할 수 있다. 깨끗한 콘크리트(Clean Concrete)에서 안정적으로 작동하던 휠도 동일한 바닥이 젖거나 오염되면 견인력을 잃을 수 있다. 따라서 산업용 이동로봇(Industrial Mobile Robot)은 공칭 건조 바닥 측정값(Nominal Dry-Floor Measurement)에만 의존하지 않고 대표적인 최악 조건(Worst-Case Surface Conditions)에서 마찰을 평가해야 한다.

마찰 거동은 미끄럼 속도(Sliding Velocity)에도 의존한다. 일부 재료 계면(Material Interface)에서는 미끄럼이 시작될 때 마찰이 감소한 다음 속도가 증가하면서 다시 변화하는 특성이 나타난다. 고무 마찰(Rubber Friction)은 점탄성 변형(Viscoelastic Deformation), 점착, 온도에 의해 속도에 따라 비선형적으로 변화할 수 있다. 매우 낮은 속도에서는 스틱--슬립 현상(Stick--Slip Behavior)이 진동성 운동(Oscillatory Motion)과 위치결정 오차(Positioning Error)를 발생시킬 수 있다. 이러한 영향은 정밀 도킹(Precision Docking), 저속 조작(Low-Speed Manipulation), 제어된 차량 정지(Controlled Vehicle Stopping)에서 중요하다.

종방향 마찰(Longitudinal Friction)은 가속과 제동을 지원하며, 횡방향 마찰(Lateral Friction)은 조향과 측방향 운동(Sideways Motion)에 대한 저항을 가능하게 한다. 두 힘 성분(Force Components)은 동일한 휠--지면 접촉 영역(Wheel--Ground Contact Region)에서 발생하므로 일반적으로 독립적으로 최대화할 수 없다. 단순화된 마찰원 모델(Friction-Circle Model)은 두 성분의 합성 크기(Combined Magnitude)를 가용 마찰 용량(Available Friction Capacity) 이내로 제한한다. 더욱 상세한 타이어 모델(Tire Model)은 마찰타원(Friction Ellipse) 또는 실험적으로 식별된 관계(Experimentally Identified Relationship)를 사용하여 방향별 차이를 설명한다.

제동 중에는 접촉 계면이 차량 운동에 반대되는 종방향 힘(Longitudinal Force)을 생성해야 한다. 과도한 제동 토크(Braking Torque)는 휠 잠김(Wheel Lockup)을 발생시켜 제어된 구름 운동 대신 지속적인 미끄럼(Sustained Sliding)을 유발할 수 있다. 이는 표면과 타이어 특성에 따라 조향 제어 능력(Steering Authority)을 감소시키고 정지 성능(Stopping Performance)을 변화시킬 수 있다. 따라서 제동 제어기(Braking Controller)는 유효 마찰을 유지하면서 불안정한 휠 거동을 방지하도록 휠 토크와 슬립(Slip)을 조절해야 한다.

가속 중에는 요구 접선력이 가용 견인력을 초과할 경우 과도한 구동 토크(Drive Torque)에 의해 휠 공회전(Wheel Spin)이 발생할 수 있다. 휠 공회전은 에너지를 낭비하고 타이어 마모(Tire Wear)를 증가시키며 느슨한 지형(Loose Terrain)을 교란할 수 있다. 연약 토양(Soft Soil)에서는 지속적인 공회전이 지면 재료를 파내고 휠 침하(Wheel Sinkage)를 증가시켜 이동 불능(Immobilization) 위험을 초래할 수 있다. 효과적인 추진 제어(Propulsion Control)는 필요한 차량 운동을 위한 충분한 토크를 제공하면서 불필요한 슬립을 제한해야 한다.

횡방향 마찰은 특히 선회(Cornering)와 횡경사 통과(Cross-Slope Traversal)에서 중요하다. 차량은 곡선 궤적(Curved Trajectory)을 따라 이동하거나 중력에 의한 측방향 운동(Gravity-Induced Sideways Movement)에 저항하기 위해 충분한 횡방향 힘(Lateral Force)을 생성해야 한다. 요구되는 힘이 가용 횡방향 견인력(Available Lateral Traction)을 초과하면 종방향 휠 속도(Longitudinal Wheel Speed)가 정상적으로 보이더라도 차량이 미끄러질 수 있다. 이로 인한 안정성 위험(Stability Risk)은 지형 경사(Terrain Inclination), 차량 속도(Vehicle Speed), 무게중심 위치(Center-of-Gravity Position), 휠 하중(Wheel Loading)에 따라 달라진다.

마찰과 차량 전복(Vehicle Rollover)은 서로 다른 물리적 한계를 나타낸다. 로봇은 기하학적 전복 임계값(Geometric Tipping Threshold)에 도달하기 전에 미끄러지기 시작할 수도 있고, 충분한 마찰로 미끄럼이 방지되는 상태에서 전복될 수도 있다. 지배적인 고장 형태(Governing Failure Mode)는 표면 마찰(Surface Friction), 무게중심 높이(Center-of-Gravity Height), 윤거(Track Width), 경사각(Slope Angle), 동적 하중(Dynamic Loading)에 따라 결정된다. 따라서 이동성 평가(Mobility Assessment)에서는 안전한 운용 한계(Safe Operating Limits)를 정의하기 전에 미끄럼 저항(Sliding Resistance)과 전복 안정성(Rollover Stability)을 별도로 평가해야 한다.

다륜 차량(Multiwheel Vehicle)에서는 수직하중과 표면 조건이 동일하지 않기 때문에 휠마다 마찰 용량이 달라진다. 혼합 지형(Mixed Terrain)을 통과하는 6륜 로봇(Six-Wheel Robot)은 일부 휠이 고마찰 포장도로(High-Friction Pavement)에 있고 다른 휠은 느슨한 자갈 위에 있을 수 있다. 균일한 토크 분배(Uniform Torque Distribution)는 저견인 접촉부(Low-Traction Contact)에 과도한 요구를 가하면서 다른 휠의 유효 견인력을 충분히 활용하지 못할 수 있다. 신뢰할 수 있는 접촉 조건 추정(Contact Condition Estimation)이 가능하다면 독립 휠 제어(Independent Wheel Control)를 통해 힘 분배(Force Allocation)를 개선할 수 있다.

스키드 조향 차량(Skid-Steered Vehicle)은 방향을 변경하기 위해 제어된 횡방향 미끄럼(Controlled Lateral Sliding)에 의존한다. 선회저항(Turning Resistance)은 타이어 마찰, 수직하중 분포(Normal-Load Distribution), 휠 간격(Wheel Spacing), 지형 변형(Terrain Deformation)에 따라 달라진다. 고마찰 표면(High-Friction Surface)은 조향 토크 요구량(Steering Torque Requirement)과 기계적 응력(Mechanical Stress)을 증가시킬 수 있으며, 저마찰 표면(Low-Friction Surface)은 방향 제어 능력(Directional Control)을 감소시킬 수 있다. 스키드 조향용 마찰 모델(Friction Model)은 유효 종방향 추진력(Useful Longitudinal Propulsion)과 횡방향 스크러빙 손실(Lateral Scrubbing Losses)을 구분해야 한다.

마찰계수(Friction Coefficient)는 일반적으로 제어된 미끄럼 시험(Controlled Sliding Test), 견인력 측정(Traction Measurement), 제동 실험(Braking Experiment), 계측 휠 시험(Instrumented Wheel Testing)을 통해 추정한다. 시험 결과는 표면 준비 상태(Surface Preparation), 수직하중, 온도, 미끄럼 속도, 측정 절차(Measurement Procedure)에 따라 달라진다. 특정 재료 조합에서 얻은 값은 다른 조합에 자동으로 적용할 수 없다. 자율이동로봇에서는 가능한 한 실제 휠 구조(Wheel Construction)와 운용 조건을 재현하여 시험해야 한다.

마찰 측정 프로그램(Friction Measurement Program)은 정지 상태에서 운동이 시작되는 거동(Static Breakaway Behavior)과 지속적인 미끄럼 거동(Sustained Sliding Behavior)을 구분해야 한다. 정적 시험(Static Test)은 전체적인 운동을 시작하는 데 필요한 접선력을 식별하며, 동적 시험(Dynamic Test)은 지속적인 미끄럼 중의 저항을 특성화한다. 반복 측정(Repeated Measurement)은 오염, 마모(Wear), 온도, 표면 노화(Surface Aging)에 따른 변동성을 확인하는 데 도움이 된다. 의미 있는 공학적 비교(Engineering Comparison)를 위해서는 시험 방법(Test Method)과 불확실성(Uncertainty)을 보고하는 것이 필수적이다.

시뮬레이션 모델(Simulation Model)은 다양한 복잡도 수준에서 마찰을 표현한다. 쿨롱 마찰(Coulomb Friction)은 초기 힘 계산(Preliminary Force Calculation)에 적합한 계산 효율적인 근사법(Computationally Efficient Approximation)을 제공한다. 정규화된 마찰 법칙(Regularized Friction Law)은 미끄럼 속도가 0에 가까운 영역에서 수치적 안정성(Numerical Stability)을 개선할 수 있으며, 상세 타이어 모델(Detailed Tire Model)은 슬립에 따른 종방향 및 횡방향 힘(Slip-Dependent Longitudinal and Lateral Forces)을 설명한다. 모델 복잡도(Model Complexity)는 적용 분야(Application), 확보 가능한 보정 데이터(Calibration Data), 요구 예측 정확도(Required Prediction Accuracy)에 맞추어야 한다.

마찰 추정(Friction Estimation)은 실시간 이동 제어(Real-Time Mobility Control)에도 활용될 수 있다. 휠 속도(Wheel Speed), 모터 토크, 차량 가속도(Vehicle Acceleration), 관성 측정값(Inertial Measurements)은 견인 조건(Traction Conditions)에 대한 간접적인 정보를 제공한다. 그러나 구동계 손실(Drivetrain Losses), 경사력(Slope Forces), 휠 동역학(Wheel Dynamics)이 관측값에 영향을 주기 때문에 이러한 신호만으로 마찰을 항상 유일하게 식별할 수 있는 것은 아니다. 신뢰할 수 있는 추정을 위해서는 적절한 모델, 센서 보정(Sensor Calibration), 접촉 계면의 충분한 가진(Sufficient Excitation)이 필요하다.

안전여유(Safety Margin)는 이상적인 표면 조건(Ideal Surface Conditions)을 가정하기보다 가용 마찰의 불확실성을 고려해야 한다. 특정 경사 또는 제동거리(Braking Distance)를 기준으로 설계된 차량도 오염이나 하중이동(Load Transfer)으로 견인력이 감소하면 안전하지 않을 수 있다. 보수적인 운용 범위(Conservative Operating Envelope)는 측정 또는 추정된 표면 조건에 따라 속도, 가속도, 제동 요구량(Braking Demand), 허용 경사(Allowable Slope)를 제한할 수 있다. 이러한 한계는 제어된 시험(Controlled Testing)을 통해 검증되어야 한다.

정지마찰과 동마찰은 견인력 생성(Traction Generation), 제동 능력(Braking Capability), 조향 응답(Steering Response), 미끄럼 안정성(Sliding Stability)의 물리적 기초를 제공한다. 두 마찰 메커니즘의 통합 분석(Combined Analysis)은 휠 하중과 표면 특성을 제어된 운동(Controlled Motion)에 필요한 힘과 연결한다. 점착과 미끄럼을 구분하고 하중 민감도를 고려하며 대표적인 지형 조건에서 마찰 모델을 검증함으로써 엔지니어는 더욱 신뢰할 수 있는 이동 시스템(Mobility System)과 안전한 자율 제어 전략(Autonomous Control Strategy)을 개발할 수 있다.

## 03.05 Longitudinal and Lateral Slip

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

종방향 슬립(Longitudinal Slip)과 횡방향 슬립(Lateral Slip)은 추진(Propulsion), 제동(Braking), 조향(Steering) 과정에서 휠과 지지 지형(Supporting Terrain) 사이에 발생하는 상대운동(Relative Motion)을 설명한다. 이러한 현상은 휠의 회전과 방향이 의도한 차량 운동(Vehicle Movement)을 얼마나 효과적으로 생성하는지를 결정한다. 슬립이 항상 견인력(Traction)의 완전한 상실을 의미하는 것은 아니며, 제어된 타이어 변형(Controlled Tire Deformation)은 전체적인 미끄럼(Gross Sliding)이 발생하기 전에도 유효한 힘을 생성할 수 있다. 두 슬립 성분을 이해하는 것은 이동성(Mobility), 안정성(Stability), 에너지 효율(Energy Efficiency)을 예측하는 데 필수적이다.

종방향 슬립은 구동 또는 제동되는 휠의 원주속도(Circumferential Speed)가 지면에 대한 전진속도(Forward Velocity)와 다를 때 발생한다. 가속 중에는 휠 회전속도(Wheel Rotational Speed)가 순수 구름 운동(Pure Rolling Motion)에 필요한 속도를 초과할 수 있다. 제동 중에는 휠 회전속도가 대응하는 차량 운동보다 느려질 수 있다. 이러한 슬립은 회전운동(Rotational Motion)과 병진운동(Translational Motion) 사이의 차이를 반영하며 견인력 활용도(Traction Utilization)를 나타내는 중요한 지표를 제공한다.

종방향 슬립률(Longitudinal Slip Ratio)은 일반적으로 휠 각속도(Wheel Angular Velocity), 유효 구름 반경(Effective Rolling Radius), 휠 중심의 종방향 속도(Longitudinal Wheel-Center Velocity)를 이용하여 계산한다. 특히 기준속도(Reference Velocity)를 선택할 때 구동과 제동에 서로 다른 정의 방식(Convention)이 사용된다. 차량 속도가 0에 가까워지면 분모가 0에 접근하므로 일반적인 슬립률은 수치적으로 불안정(Numerically Unstable)해질 수 있다. 따라서 실제 제어 시스템(Control System)은 정규화(Regularization), 속도 임계값(Velocity Threshold), 대체 저속 계산식(Alternative Low-Speed Formulation)을 사용한다.

공기압 타이어(Pneumatic Tire)가 상당한 견인력을 생성하려면 소량의 종방향 슬립이 필요한 경우가 많다. 접촉 패치(Contact Patch) 내부의 탄성변형(Elastic Deformation)은 추진력 또는 제동력을 전달하는 전단응력(Shear Stress)을 생성한다. 슬립이 증가하면 종방향 힘(Longitudinal Force)은 일반적으로 특정 조건에서 최대값(Peak Value)을 향해 증가한다. 이 영역을 초과하면 추가적인 슬립은 유효 견인력을 감소시키는 동시에 에너지 소산(Energy Dissipation), 타이어 마모(Tire Wear), 불안정성(Instability)을 증가시킬 수 있다.

종방향 슬립과 견인력 사이의 관계는 수직하중(Normal Load), 타이어 구조(Tire Construction), 표면 마찰(Surface Friction), 운용 조건(Operating Conditions)에 따라 달라진다. 건조한 포장도로(Dry Pavement)에서는 타이어가 중간 수준의 슬립률에서 뚜렷한 견인력 최대값(Traction Peak)을 나타낼 수 있다. 느슨한 토양(Loose Soil)에서는 힘의 응답(Force Response)이 입자 변위(Particle Displacement), 전단변형(Shear Deformation), 침하(Sinkage)에도 의존한다. 따라서 강체 포장도로(Rigid Pavement)에 적합한 슬립 목표값(Slip Target)을 모래(Sand), 자갈(Gravel), 진흙(Mud)에 그대로 적용할 수는 없다.

과도한 구동 슬립(Excessive Driving Slip)은 휠 공회전(Wheel Spin)을 발생시키며, 이때 회전운동은 증가하지만 차량의 병진운동(Vehicle Translation)은 그에 비례하여 개선되지 않는다. 이러한 상태는 추진 에너지(Propulsion Energy)를 낭비하고 열 발생(Heat Generation), 트레드 마모(Tread Wear), 표면 손상(Surface Damage)을 유발할 수 있다. 변형 가능한 지형(Deformable Terrain)에서는 공회전이 토양을 파내고 휠 침하를 증가시킬 수 있다. 따라서 견인력 제어(Traction Control)는 힘 생성에 기여하는 유효 슬립(Useful Slip)과 이동성을 감소시키는 과도한 슬립을 구분해야 한다.

제동 슬립(Braking Slip)은 제동 토크(Braking Torque)가 전진운동에 대한 휠 회전속도를 감소시킬 때 발생한다. 제동 요구량(Braking Demand)이 가용 마찰력(Available Friction)을 초과하면 휠은 잠김 상태(Wheel Lockup)에 접근하여 표면 위에서 미끄러질 수 있다. 지속적인 미끄럼(Sustained Sliding)은 방향 제어(Directional Control)를 감소시키고 정지거리(Stopping Distance)를 변화시킬 수 있다. 효과적인 제동 제어(Braking Control)는 최대 제동 토크가 항상 최대 감속도(Maximum Deceleration)를 생성한다고 가정하지 않고, 가용 타이어--지면 힘(Tire--Ground Force)에 따라 토크와 슬립을 조절한다.

횡방향 슬립은 휠 운동에 의도한 구름 방향(Intended Rolling Direction)과 수직인 성분이 포함될 때 발생한다. 이는 일반적으로 휠 진행 방향(Wheel Heading)과 속도 벡터(Velocity Vector)의 방향 차이로 정의되는 슬립각(Slip Angle)을 통해 표현된다. 타이어 변형은 이러한 운동에 저항하는 횡방향 힘(Lateral Force)을 생성한다. 슬립각과 횡방향 힘 사이의 관계는 조향 동역학(Steering Dynamics)과 방향 안정성(Directional Stability)의 핵심 요소이다.

작은 슬립각에서는 횡방향 타이어 힘(Lateral Tire Force)을 코너링 강성(Cornering Stiffness)을 이용하여 슬립각에 비례하는 것으로 근사할 수 있다. 이러한 선형 근사(Linear Approximation)는 초기 차량 모델(Preliminary Vehicle Model)과 낮은 조향 요구 조건(Low-Demand Steering Conditions)에 유용하다. 슬립각이 커지면 타이어 힘은 비선형적(Nonlinear)이 되고 결국 마찰 한계 영역(Friction-Limited Region)에 접근한다. 코너링 강성 자체도 수직하중, 타이어 구조, 공기압(Inflation Pressure), 표면 조건(Surface Conditions)에 따라 달라진다.

종방향 슬립과 횡방향 슬립은 동일한 접촉 패치를 통해 힘을 전달해야 하므로 서로 상호작용한다. 강한 가속이나 제동은 조향에 사용할 수 있는 횡방향 힘을 감소시킬 수 있다. 마찬가지로 급격한 선회(Aggressive Cornering)는 남아 있는 종방향 견인력 용량(Longitudinal Traction Capacity)을 제한할 수 있다. 복합 슬립 모델(Combined-Slip Model)은 마찰타원(Friction Ellipse) 또는 보정된 타이어 힘 관계(Calibrated Tire-Force Relationship)를 이용하여 이러한 결합을 표현하며, 독립적인 힘 한계(Independent Force Limit)를 사용하는 것보다 현실적인 예측을 지원한다.

슬립 거동(Slip Behavior)은 강체 산업용 휠(Rigid Industrial Wheel)과 유연한 공기압 타이어(Compliant Pneumatic Tire) 사이에서 다르게 나타난다. 경질 휠(Hard Wheel)은 탄성변형이 제한적이며 미끄럼 상태로의 전이가 상대적으로 급격하게 발생할 수 있다. 공기압 타이어는 접촉 패치 전체에 변형을 분산시키고 점진적인 국부 전단(Progressive Local Shear)을 통해 힘을 생성할 수 있다. 타이어 재료(Tire Material), 트레드 형상(Tread Geometry), 온도(Temperature), 접촉압력(Contact Pressure)이 이러한 차이에 영향을 주므로 휠별 보정(Wheel-Specific Calibration)이 중요하다.

스키드 조향 로봇(Skid-Steered Robot)은 섀시(Chassis)를 회전시키기 위해 의도적으로 횡방향 슬립을 발생시킨다. 선회 중에는 개별 휠이 종방향 운동(Longitudinal Motion)과 횡방향 스크러빙(Lateral Scrubbing)의 서로 다른 조합을 경험한다. 필요한 조향 토크(Steering Torque)는 수직하중 분포(Normal-Load Distribution), 표면 마찰, 휠 간격(Wheel Spacing), 지형 변형(Terrain Deformation)에 따라 달라진다. 과도한 스크러빙은 특히 고마찰 산업용 바닥(High-Friction Industrial Floor)에서 에너지 소비(Energy Consumption)와 기계적 응력(Mechanical Stress)을 증가시킨다.

다륜 플랫폼(Multiwheel Platform)에서는 선회 중 각 휠이 서로 다른 기하학적 경로(Geometric Path)를 따르기 때문에 슬립의 복잡성이 추가된다. 6륜 로봇(Six-Wheel Robot)은 모터 명령(Motor Command)이 조정되어 있더라도 차축(Axle)마다 서로 다른 슬립률과 횡방향 속도(Lateral Velocity)를 경험할 수 있다. 서스펜션 운동(Suspension Movement)과 불규칙한 지형(Uneven Terrain)은 국부 휠 속도(Local Wheel Velocity)와 수직하중을 추가로 변화시킨다. 따라서 정확한 모델링(Modeling)을 위해서는 각 휠의 슬립을 개별적으로 계산해야 한다.

슬립 추정(Slip Estimation)은 일반적으로 휠 엔코더(Wheel Encoder), 관성 측정(Inertial Measurement), 차량 속도 추정(Vehicle Velocity Estimation), 위치추정 정보(Localization Information)를 결합한다. 휠 엔코더는 회전속도를 제공하지만 실제 지면 기준 운동(True Ground-Relative Motion)을 독립적으로 확인할 수는 없다. 관성 센서(Inertial Sensor)는 가속도(Acceleration)와 요각속도(Yaw Rate)를 추정하는 데 도움이 되며, 시각 주행거리계(Visual Odometry), 라이다(LiDAR), 외부 위치결정 시스템(External Positioning System)은 추가적인 운동 기준(Motion Reference)을 제공할 수 있다. 센서 융합(Sensor Fusion)은 개별 측정값의 신뢰성이 낮아질 때 슬립 관측 가능성(Slip Observability)을 개선한다.

슬립 추정은 저속(Low Speed), 급격한 과도 상태(Rapid Transient), 변형성이 매우 높은 지형(Highly Deformable Terrain)에서 어려워진다. 휠 반경 불확실성(Wheel-Radius Uncertainty), 타이어 처짐(Tire Deflection), 센서 잡음(Sensor Noise), 위치추정 오차(Localization Error)는 계산된 슬립률을 왜곡할 수 있다. 경사면(Slope)에서는 중력에 의한 가속(Gravity-Induced Acceleration)이 휠 동역학(Wheel Dynamics)의 해석을 복잡하게 만들 수 있다. 신뢰할 수 있는 추정을 위해서는 일관된 좌표계(Coordinate Frame), 보정된 센서(Calibrated Sensor), 불확실성과 운용 한계(Operating Limits)에 대한 명시적인 처리가 필요하다.

견인력 제어는 슬립 추정값을 이용하여 모터 토크(Motor Torque)를 조절하고 효과적인 추진(Effective Propulsion)을 유지한다. 제어기(Controller)는 과도한 휠 공회전이 감지되면 토크를 감소시키거나 서로 다른 견인 조건(Traction Conditions)을 가진 휠 사이에 구동력을 재분배할 수 있다. 그러나 슬립을 무조건 감소시키면 특정 표면에서는 유효 견인력도 감소할 수 있다. 제어 목표값(Control Target)은 지형 특성(Terrain Characteristics), 차량 하중(Vehicle Loading), 슬립과 생성된 힘 사이의 관계를 반영해야 한다.

횡방향 슬립 모니터링(Lateral Slip Monitoring)은 조향 제어(Steering Control)와 안정성 평가(Stability Assessment)를 지원한다. 과도한 횡방향 속도는 명령된 궤적(Commanded Trajectory)이 가용 타이어--지면 마찰(Available Tire--Ground Friction)을 초과한다는 신호일 수 있다. 제어기는 속도를 줄이거나 조향 요구량(Steering Demand)을 제한하거나 계획된 경로(Planned Path)를 수정하여 대응할 수 있다. 횡경사(Cross Slope)에서 운용되는 로봇은 급격한 조향이 없어도 중력에 의해 측방향 운동이 발생할 수 있으므로 횡방향 슬립 감지(Lateral Slip Detection)가 특히 중요하다.

슬립은 휠 회전이 더 이상 지면 변위(Ground Displacement)에 직접 대응하지 않기 때문에 주행거리계 정확도(Odometry Accuracy)에도 영향을 준다. 종방향 휠 공회전은 엔코더 기반 시스템(Encoder-Based System)이 이동거리를 과대평가하게 만들며, 제동 슬립은 다른 형태의 변위 오차(Displacement Error)를 발생시킬 수 있다. 횡방향 스크러빙은 기존의 비홀로노믹 휠 모델(Nonholonomic Wheel Model)이 정확하게 표현하지 못하는 운동을 생성한다. 이러한 영향은 독립적인 센싱(Independent Sensing)으로 보정하지 않으면 위치추정 드리프트(Localization Drift)로 누적될 수 있다.

에너지 효율은 접촉 계면에서 발생하는 상대운동이 기계적 에너지(Mechanical Energy)를 소산시키기 때문에 슬립과 밀접하게 관련된다. 과도한 종방향 슬립은 차량 운동의 비례적인 증가 없이 모터 동력(Motor Power)을 소비한다. 횡방향 스크러빙도 선회 중 유사한 손실을 발생시킨다. 연약지형(Soft Terrain)에서는 토양을 변형시키고 이동시키는 데 추가 에너지가 소비된다. 구름저항(Rolling Resistance)과 슬립을 함께 평가하면 이동 에너지 요구량(Mobility Energy Demand)을 더욱 종합적으로 이해할 수 있다.

실험적 슬립 특성 분석(Experimental Slip Characterization)에는 휠 속도, 차량 운동, 인가 토크(Applied Torque), 접촉 조건(Contact Conditions)에 대한 동기화된 측정(Synchronized Measurement)이 필요하다. 제어된 가속 시험(Controlled Acceleration Test), 제동 시험(Braking Test), 선회 시험(Turning Test)을 통해 슬립과 생성된 힘 사이의 관계를 확인할 수 있다. 시험은 대표적인 하중(Load), 표면(Surface), 속도(Speed) 조건을 포함해야 한다. 결과에는 슬립 정의(Slip Definition), 기준속도(Reference Velocity), 센서 불확실성(Sensor Uncertainty), 측정 관계가 유효한 조건을 명시해야 한다.

시뮬레이션 모델(Simulation Model)은 단순화된 슬립--힘 곡선(Slip--Force Curve)부터 상세한 타이어 및 지형역학 공식(Terramechanics Formulation)까지 다양하다. 축소차수 모델(Reduced-Order Model)은 실시간 제어(Real-Time Control)와 초기 차량 성능 분석(Preliminary Vehicle Performance Analysis)을 지원한다. 더욱 상세한 접근법은 복합 슬립, 과도 타이어 변형(Transient Tire Deformation), 토양 전단 거동(Soil Shear Behavior)을 고려한다. 모델 선택(Model Selection)은 견인력 예측(Traction Prediction), 조향 응답(Steering Response), 지형 통과 가능성 평가(Terrain Traversability Assessment)에 필요한 정확도와 계산 비용(Computational Cost) 사이의 균형을 고려해야 한다.

종방향 슬립과 횡방향 슬립은 휠 운동학(Wheel Kinematics), 접촉 역학(Contact Mechanics), 차량 제어(Vehicle Control)를 직접적으로 연결한다. 두 슬립의 통합 분석(Combined Analysis)은 다양한 지형 조건에서 추진 손실(Propulsion Losses), 제동 한계(Braking Limitations), 조향 거동(Steering Behavior), 주행거리계 오차(Odometry Errors)를 설명한다. 슬립을 일관되게 측정하고 힘 관계(Force Relationship)를 검증하며 표면 특성에 맞게 제어 전략(Control Strategy)을 조정함으로써 엔지니어는 견인 효율(Traction Efficiency), 방향 안정성(Directional Stability), 자율 이동 신뢰성(Autonomous Mobility Reliability)을 향상시킬 수 있다.

## 03.06 Rigid and Deformable Wheel Models

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

강체 휠 모델(Rigid Wheel Model)과 변형 가능한 휠 모델(Deformable Wheel Model)은 휠이 힘을 전달하고 지지 지형(Supporting Terrain)과 상호작용하는 방식을 서로 다르게 표현한다. 강체 휠 모델은 하중이 작용해도 휠 형상(Wheel Geometry)이 변하지 않는다고 가정하는 반면, 변형 가능한 휠 모델은 구조적 처짐(Structural Deflection)과 접촉 조건(Contact Conditions)의 변화를 고려한다. 두 접근법 모두 이동로봇(Mobile Robotics)에 유용하지만, 정확도는 휠 구조(Wheel Construction), 지형 특성(Terrain Properties), 하중 조건(Loading Conditions), 분석 대상 물리 현상(Physical Phenomena)에 따라 달라진다.

강체 휠 모델은 휠을 고정된 반경(Radius), 폭(Width), 회전관성(Rotational Inertia)을 가진 기하학적 물체(Geometric Body)로 단순화한다. 접촉력(Contact Force)은 선택한 모델링 방식(Formulation)에 따라 이상화된 점(Point), 선(Line), 분포 접촉 영역(Distributed Contact Region)을 통해 작용한다. 이러한 표현은 계산 효율(Computational Efficiency)이 높으며 초기 차량 동역학(Preliminary Vehicle Dynamics), 장애물 형상(Obstacle Geometry), 운동 계획(Motion Planning)에 적합하다. 그러나 타이어 유연성(Tire Compliance)이 힘 전달(Force Transmission)이나 에너지 손실(Energy Loss)에 크게 영향을 미치는 경우에는 한계가 뚜렷해진다.

이상적인 강체 평면(Ideal Rigid Plane) 위를 구르는 강체 휠의 접촉 형상은 휠 반경과 지면 법선(Ground Normal)을 이용하여 설명할 수 있다. 순수 구름 운동(Pure Rolling Motion)에서는 휠 중심 속도(Wheel-Center Velocity)가 각속도(Angular Velocity)와 구름 반경(Rolling Radius)의 곱과 같다. 수직 및 접선 접촉 반력(Normal and Tangential Contact Reactions)은 힘과 모멘트 평형(Force and Moment Equilibrium)을 만족한다. 이러한 이상화는 재료 변형(Material Deformation)을 명시적으로 모델링하지 않고도 필요한 구동 토크(Driving Torque), 마찰 한계(Friction Limits), 차량 가속도(Vehicle Acceleration)를 계산할 수 있도록 한다.

강체 휠 모델은 단차(Step), 연석(Curb), 간극(Gap), 기하학적 통과 한계(Geometric Traversal Limits)를 평가할 때 여전히 유용하다. 휠 반경은 장애물 접촉 위치(Obstacle Contact Location)와 작용하는 힘에 관련된 모멘트 암(Lever Arm)을 결정한다. 그러나 유연한 타이어(Compliant Tire)의 형상이 변화하는 경우 강체 모델은 충격의 심각도(Impact Severity)를 과대평가하거나 장애물 접촉 상태(Obstacle Engagement)를 부정확하게 표현할 수 있다. 따라서 공학적 예측(Engineering Prediction)에서는 기하학적 통과 가능성(Geometric Feasibility)과 변형 접촉 조건(Deformable Contact Conditions)에서의 실제 통과 성능(Actual Traversal Performance)을 구분해야 한다.

변형 가능한 휠 모델은 수직하중(Vertical Loading), 구동 토크, 제동(Braking), 횡방향 힘(Lateral Forces)에 의해 발생하는 타이어 형상 변화를 표현한다. 그 거동은 고무 탄성(Rubber Elasticity), 카커스 구조(Carcass Construction), 공기압(Inflation Pressure), 트레드 형상(Tread Geometry), 내부 감쇠(Internal Damping)에 따라 달라진다. 접촉 패치(Contact Patch)는 압력(Pressure)과 전단응력(Shear Stress)이 공간적으로 변화하는 유한 영역(Finite Region)이 된다. 이러한 분포는 견인력 생성(Traction Generation), 구름저항(Rolling Resistance), 조향 응답(Steering Response), 유효 구름 반경(Effective Rolling Radius)에 영향을 준다.

타이어의 수직 강성(Vertical Tire Stiffness)은 작용하는 수직하중의 변화와 반경방향 처짐(Radial Deflection) 사이의 관계를 나타낸다. 단순화된 선형 스프링 모델(Linear Spring Model)은 제한된 운용 범위(Operating Range)에서 적절한 예측을 제공할 수 있지만, 큰 변형을 설명하려면 비선형 강성 함수(Nonlinear Stiffness Function)가 필요하다. 타이어 강성은 공기압, 하중 이력(Loading History), 온도(Temperature)에 따라서도 달라질 수 있다. 동적 모델(Dynamic Model)은 반복적인 압축(Compression)과 복원(Recovery) 과정에서 발생하는 과도 응답(Transient Response)과 에너지 소산(Energy Dissipation)을 표현하기 위해 감쇠(Damping)를 도입한다.

변형 가능한 타이어의 유효 구름 반경은 무부하 기하학적 반경(Unloaded Geometric Radius)과 다르다. 타이어 압축(Tire Compression)은 휠 중심 높이(Wheel-Center Height)를 변화시키며, 구름 운동학(Rolling Kinematics)은 회전운동과 실제 지면 변위(Actual Ground Displacement) 사이의 관계에 따라 결정된다. 따라서 하중 반경(Loaded Radius)과 유효 구름 반경은 서로 다른 물리량이다. 이러한 차이는 특히 적재하중(Payload)이 변화하는 조건에서 휠 속도 해석(Wheel-Speed Interpretation), 주행거리계(Odometry), 모터 속도 선정(Motor-Speed Selection), 슬립 추정(Slip Estimation)에 영향을 준다.

접촉압력 분포(Contact Pressure Distribution)는 변형 가능한 휠 모델링의 핵심 요소이다. 수직력을 하나의 이상화된 점에 집중시키는 대신, 모델은 접촉 패치 전체에 하중을 분산시킨다. 압력은 타이어 구조, 국부 곡률(Local Curvature), 수직하중, 표면 형상(Surface Geometry)에 따라 달라진다. 압력 분포를 적분(Integration)하면 전체 수직 반력(Total Normal Reaction)을 얻을 수 있으며, 그 작용 위치는 접촉 모멘트(Contact Moment)를 결정하고 구름저항에 영향을 준다.

접선 접촉 거동(Tangential Contact Behavior)을 표현하려면 마찰(Friction), 점착(Adhesion), 국부 전단변형(Local Shear Deformation)을 설명하는 추가적인 구성 관계(Constitutive Relationships)가 필요하다. 접촉 패치의 일부 영역은 국부적으로 부착된 상태(Local Attachment)를 유지하는 반면 다른 영역에서는 미세슬립(Microslip)이 발생할 수 있다. 구동 토크나 제동 토크가 증가하면 전체적인 미끄럼(Gross Sliding)이 발생하기 전에 전단응력 분포가 변화한다. 따라서 변형 가능한 타이어 모델은 순수한 강체 접촉 근사(Rigid Contact Approximation)보다 작은 슬립률(Slip Ratio)에서의 힘 생성을 더욱 현실적으로 설명할 수 있다.

횡방향 변형(Lateral Deformation)은 조향 응답과 선회력(Cornering Force)을 예측하는 데 중요하다. 유연한 타이어는 휠 진행 방향(Wheel Heading)이 실제 이동 방향(Direction of Travel)과 다를 때 횡방향 전단변위(Lateral Shear Displacement)를 발생시킨다. 작은 슬립각(Slip Angle)에서는 코너링 강성(Cornering Stiffness)을 이용하여 발생하는 힘을 근사할 수 있다. 큰 슬립각에서는 비선형 마찰(Nonlinear Friction)과 변형 효과(Deformation Effects)가 중요해진다. 자율 조향(Autonomous Steering)을 위한 모델은 검증된 운용 범위(Validated Operating Range) 내에서 이러한 전이를 표현해야 한다.

구름저항은 강체 휠과 변형 가능한 휠 표현 사이의 또 다른 중요한 차이를 제공한다. 완전한 강체의 평탄한 표면(Perfectly Rigid, Level Surface) 위를 구르는 이상적인 강체 휠에는 변형으로 인한 구름 손실(Deformation-Related Rolling Loss)이 존재하지 않는다. 실제 타이어는 점탄성 히스테리시스(Viscoelastic Hysteresis)와 반복적인 구조 변형(Structural Deformation)을 통해 에너지를 소산시킨다. 단순화된 모델은 경험적 저항력(Empirical Resistance Force) 또는 저항 토크(Resistance Torque)를 도입하는 반면, 상세 모델은 재료 거동(Material Behavior)과 접촉응력 분포(Contact Stress Distribution)로부터 손실을 예측한다.

변형 가능한 지형(Deformable Terrain)과 상호작용하는 강체 휠은 다른 관점에서 해석해야 한다. 휠 자체는 형상을 유지하지만 그 아래의 토양(Soil)은 침하(Sinkage), 다짐(Compaction), 전단(Shear)을 경험할 수 있다. 이때 접촉 형상은 휠 변형만이 아니라 침투 깊이(Penetration Depth)와 지형 응답(Terrain Response)에 따라 결정된다. 지형역학 모델(Terramechanics Model)은 압력--침하 관계(Pressure--Sinkage Relationship)와 전단 거동(Shear Behavior)을 설명하여 강체 휠 형상과 변형 가능한 지면 역학(Deformable Ground Mechanics)을 결합할 수 있도록 한다.

휠과 지형이 모두 변형되는 경우에는 두 요소의 유연성(Compliance)이 함께 작용하므로 상호작용이 더욱 복잡해진다. 연약 토양(Soft Soil) 위의 공기압 타이어(Pneumatic Tire)는 지형에 바퀴자국(Rut)이 형성되는 동시에 타이어 자체가 편평해질 수 있다. 이때 발생하는 접촉면적(Contact Area), 압력 분포, 침하는 어느 한쪽을 강체로 취급하면 정확하게 예측하기 어려울 수 있다. 결합 모델(Coupled Model)은 특히 저압 타이어(Low-Pressure Tire), 고중량 적재하중(Heavy Payload), 모래(Sand), 진흙(Mud), 지지력이 약한 토양(Weak Soil)에서의 운용에 중요하다.

모델 복잡도(Model Complexity)는 여러 실용적인 수준으로 구분할 수 있다. 강체 접촉 모델(Rigid-Body Contact Model)은 효율적인 기하학적 및 동적 근사(Geometric and Dynamic Approximation)를 제공한다. 집중정수 스프링--댐퍼 모델(Lumped Spring--Damper Model)은 비교적 적은 매개변수(Parameter)로 타이어의 수직 유연성(Vertical Tire Compliance)을 표현한다. 분포 접촉 모델(Distributed Contact Model)과 브러시형 모델(Brush-Type Model)은 국부 힘 생성(Local Force Generation)을 설명하며, 유한요소법(Finite Element Method)은 상세한 구조 변형을 해석한다. 각 수준은 계산 비용(Computational Cost)과 물리적 충실도(Physical Fidelity) 사이에서 서로 다른 균형을 제공한다.

변형 가능한 휠 모델이 신뢰할 수 있는 공학적 예측을 지원하려면 매개변수 식별(Parameter Identification)이 필요하다. 수직 강성, 감쇠, 구름저항, 유효 반경(Effective Radius), 슬립--힘 특성(Slip--Force Characteristics)은 제어된 실험(Controlled Experiment)을 통해 얻을 수 있다. 측정은 대표적인 수직하중, 타이어 공기압(Tire Pressure), 온도, 표면 조건(Surface Conditions)을 포함해야 한다. 특정 타이어 구조 또는 하중 범위(Loading Range)에서 식별된 매개변수는 검증 없이 다른 조건에 적용해서는 안 된다.

모델 검증(Model Validation)은 예측값과 측정된 휠 중심 변위(Wheel-Center Displacement), 접촉력, 구동 토크, 차량 운동(Vehicle Motion)을 비교해야 한다. 정적 압축 시험(Static Compression Test)은 하중--처짐 거동(Load--Deflection Behavior)을 특성화하며, 구름 시험(Rolling Test)과 견인력 시험(Traction Test)은 동적 접촉 효과(Dynamic Contact Effects)를 확인한다. 장애물 통과 실험(Obstacle Traversal Experiment)은 과도 변형(Transient Deformation)과 충격 응답(Impact Response)에 대한 근거를 제공한다. 하나의 조건에서 예측값과 측정값이 일치한다고 해서 모든 지형 등급(Terrain Classes)과 운용 속도(Operating Speeds)에서 정확도가 보장되는 것은 아니다.

다륜 로봇(Multiwheel Robot)에서는 휠 모델의 선택이 예측된 하중 분포(Load Distribution)와 섀시 안정성(Chassis Stability)에 영향을 준다. 여러 휠이 불규칙한 지면(Uneven Ground)과 상호작용할 때 강체 접촉(Rigid Contact)은 비현실적인 힘 집중(Force Concentration)을 발생시킬 수 있다. 타이어 유연성을 도입하면 접촉 연속성(Contact Continuity)과 하중 분담(Load Sharing)에 대한 추정이 개선될 수 있다. 그러나 서스펜션 강성(Suspension Stiffness), 섀시 관절 구조(Chassis Articulation), 지형 변형도 함께 고려해야 한다. 타이어 거동만으로 전체 차량 응답(Complete Vehicle Response)이 결정되는 것은 아니기 때문이다.

실시간 제어(Real-Time Control)에서는 일반적으로 과도한 계산 없이 지배적인 물리적 효과(Dominant Physical Effects)를 포착하는 축소차수 모델(Reduced-Order Model)이 선호된다. 상세한 변형 모델(Detailed Deformable Model)은 오프라인 설계(Offline Design), 부품 평가(Component Evaluation), 시뮬레이션 기반 검증(Simulation-Based Validation)에 더욱 적합하다. 실용적인 공학 절차(Engineering Workflow)에서는 기하학적 선별(Geometric Screening)에 강체 모델을 사용하고, 제어 개발(Control Development)에 유연성 모델(Compliant Model)을 적용하며, 중요한 접촉 사건(Critical Contact Event)에 고충실도 시뮬레이션(High-Fidelity Simulation)을 활용할 수 있다. 이러한 표현 사이의 일관성(Consistency)을 유지하는 것이 필수적이다.

강체 휠 모델과 변형 가능한 휠 모델은 복잡도 자체가 아니라 공학적 분석 목적(Engineering Question)에 따라 선택해야 한다. 강체 모델은 기하학과 기본 동역학(Basic Dynamics)에 대한 명확성과 효율성을 제공하는 반면, 변형 가능한 모델은 접촉압력, 유연성, 히스테리시스(Hysteresis), 슬립 의존 힘(Slip-Dependent Forces)을 표현한다. 적절한 모델 충실도(Model Fidelity)와 실험적 보정(Experimental Calibration)을 결합하면 견인력(Traction), 에너지 요구량(Energy Demand), 장애물 통과(Obstacle Traversal), 자율 이동 신뢰성(Autonomous Mobility Reliability)에 대한 예측의 신뢰도를 높일 수 있다.

## 03.07 Dimensional Analysis and Scaling Laws

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

차원해석(Dimensional Analysis)은 특정 측정 단위계(Measurement System)에 의존하지 않고 휠--지면 상호작용(Wheel--Ground Interaction)을 지배하는 물리적 관계(Physical Relationships)를 식별하는 체계적인 방법을 제공한다. 차원해석은 힘(Force), 질량(Mass), 길이(Length), 속도(Velocity), 시간(Time)과 같은 변수를 차원적으로 일관된 표현(Dimensionally Consistent Expressions)으로 구성한다. 척도 법칙(Scaling Laws)은 휠 크기(Wheel Size), 차량 질량(Vehicle Mass), 운용 조건(Operating Conditions)이 변화할 때 이러한 관계가 어떻게 달라지는지를 설명한다. 두 방법 모두 이동성 예측(Mobility Prediction), 실험 설계(Experimental Design), 로봇 플랫폼(Robotic Platform) 간 비교를 지원한다.

휠--지면 역학(Wheel--Ground Mechanics)에서 사용하는 기본 차원(Fundamental Dimensions)은 질량, 길이, 시간이다. 힘은 질량에 길이를 곱하고 시간의 제곱으로 나눈 차원을 가지며, 토크(Torque)는 여기에 길이 차원이 하나 더 추가된다. 압력(Pressure)은 단위면적당 힘을 나타내고, 동력(Power)은 단위시간당 일(Work)을 나타낸다. 물리적으로 의미 있는 모든 방정식은 차원적 동차성(Dimensional Homogeneity)을 유지해야 하므로, 차원 검증(Dimensional Checking)은 모델링 오류(Modeling Error)와 계산 오류(Calculation Error)를 발견하는 유용한 방법이다.

버킹엄 파이 정리(Buckingham Pi Theorem)는 여러 차원 변수(Dimensional Variables)가 포함된 물리적 관계를 더 적은 수의 독립적인 무차원군(Dimensionless Groups)으로 표현할 수 있음을 보여준다. 무차원군의 수는 변수의 개수와 차원 관계(Dimensional Relationships)의 계수(Rank)에 따라 결정된다. 적절한 반복 변수(Repeating Variables)를 선택하려면 물리적 판단(Physical Judgment)이 필요하다. 서로 다른 유효한 무차원군 구성(Grouping)은 동일한 현상을 설명할 수 있지만, 해석 방법과 실험적 유용성(Experimental Usefulness)은 달라질 수 있다.

휠 직경(Wheel Diameter), 폭(Width), 수직하중(Normal Load), 구동 토크(Driving Torque), 속도(Velocity), 지형 강도(Terrain Strength)는 이동성 변수(Mobility Variables)의 유용한 기본 집합을 구성한다. 무차원 비율(Dimensionless Ratios)을 이용하면 서로 다른 플랫폼에서 이러한 변수들의 복합적인 영향을 비교할 수 있다. 대표적인 예로 휠 폭을 직경으로 나눈 비율, 장애물 높이(Obstacle Height)를 휠 반경(Wheel Radius)으로 나눈 비율, 침하량(Sinkage)을 휠 반경으로 나눈 비율이 있다. 이러한 비율은 기하학적 상사성(Geometric Similarity)과 절대 크기(Absolute Size)를 구분하고, 시험 결과를 다른 조건으로 이전할 수 있는 범위를 식별하는 데 도움이 된다.

기하학적 상사성은 대응하는 치수(Corresponding Dimensions)가 동일한 척도 계수(Scale Factor)에 따라 변화할 것을 요구한다. 휠 반경, 폭, 휠베이스(Wheelbase), 장애물 치수(Obstacle Dimensions)가 모두 비례하여 증가하면 기하학적 비율(Geometric Ratios)은 변하지 않는다. 그러나 기하학적 상사성만으로 동일한 견인력(Traction), 변형(Deformation), 동적 거동(Dynamic Behavior)이 보장되지는 않는다. 재료 특성(Material Properties), 중력(Gravity), 하중 조건(Loading Conditions), 운용 속도(Operating Speed)도 관련 상사성 조건(Similarity Requirements)을 만족해야 한다.

길이 척도 계수(Length Scale Factor)에 따라 모든 치수를 균일하게 확대하면, 재료 밀도(Material Density)가 일정한 경우 체적(Volume)과 질량은 척도 계수의 세제곱에 비례하여 증가한다. 접촉 형상(Contact Geometry)이 유지되면 접촉면적(Contact Area)은 척도 계수의 제곱에 비례한다. 따라서 중량(Weight)을 공칭 접촉면적(Nominal Contact Area)으로 나눈 값은 길이 척도에 비례하여 증가한다. 이러한 결과는 기하학적으로 상사한 대형 차량이 비슷한 지면압력(Ground Pressure)을 유지하려면 타이어 유연성(Tire Compliance)이나 접촉 형상을 변경해야 할 수 있음을 설명한다.

힘과 토크는 서로 다른 척도 관계(Scaling Relationships)를 나타낸다. 일정하게 지정된 가속도(Prescribed Acceleration)에서는 관성력(Inertial Force)이 차량 질량에 비례하여 증가하지만, 휠에 필요한 토크(Required Wheel Torque)는 휠 반경에도 의존한다. 질량이 길이의 세제곱에 비례하고 가속도가 일정하다면 필요한 휠 토크는 길이의 네제곱에 비례한다. 이러한 관계는 보편적인 법칙이 아니라 조건부 관계(Conditional Relationships)이며, 기어비(Gearing), 마찰(Friction), 가속 프로파일(Acceleration Profiles), 하중 분포(Load Distribution)가 달라질 수 있기 때문이다.

구동 토크를 수직하중과 휠 반경의 곱으로 나눈 비율은 토크 요구량(Torque Demand)을 나타내는 무차원 척도(Dimensionless Measure)를 제공한다. 이 비율은 크기와 하중이 서로 다른 휠의 추진 요구량(Propulsion Requirements)을 비교하는 데 도움이 된다. 이에 대응하는 견인력 비율(Traction Ratio)은 종방향 접촉력(Longitudinal Contact Force)을 수직력(Normal Force)과 비교한다. 이러한 척도는 마찰 한계 운용(Friction-Limited Operation)을 식별하는 데 유용하지만, 실제 견인력은 슬립(Slip), 타이어 변형(Tire Deformation), 지형 전단 특성(Terrain Shear Characteristics)에도 의존한다.

프루드 수(Froude Number)는 관성 효과(Inertial Effects)와 중력 효과(Gravitational Effects)를 비교하며, 속도의 제곱을 중력가속도(Gravitational Acceleration)와 특성 길이(Characteristic Length)의 곱으로 나누어 표현할 수 있다. 기하학적 척도 변경(Geometric Scaling)에서 프루드 수를 일정하게 유지하려면 속도가 길이의 제곱근에 비례하여 변화해야 한다. 프루드 상사성(Froude Similarity)은 중력과 관성이 운동을 지배할 때 유용하지만, 타이어 히스테리시스(Tire Hysteresis), 마찰 거동(Friction Behavior), 토양 변형(Soil Deformation)까지 자동으로 보존하지는 않는다.

동적 상사성(Dynamic Similarity)은 특성 시간 척도(Characteristic Time Scale)도 고려해야 한다. 중력이 지배적인 운동에서는 특성 시간이 길이를 중력가속도로 나눈 값의 제곱근에 비례한다. 따라서 휠 회전속도(Wheel Rotational Speed)는 선속도(Linear Velocity)와 휠 반경에 일관되게 대응하도록 변화해야 한다. 실제 로봇 시스템에서는 액추에이터 대역폭(Actuator Bandwidth), 제어 주파수(Control Frequency), 서스펜션 감쇠(Suspension Damping), 모터 특성(Motor Characteristics) 때문에 기하학적 조건과 프루드 조건을 만족하더라도 완전한 동적 상사성을 구현하지 못할 수 있다.

무차원 강성비(Dimensionless Stiffness Ratios)는 휠 유연성(Wheel Compliance)과 작용 하중(Applied Loading) 사이의 관계를 설명한다. 유용한 척도 중 하나는 수직하중을 타이어 강성(Tire Stiffness)과 휠 반경의 곱으로 나눈 값이다. 동일한 강성 정의(Stiffness Definition)를 적용할 때 이 값이 유사하면 정규화된 처짐(Normalized Deflection)도 비슷하다는 것을 의미한다. 변형 가능한 휠(Deformable Wheel)에서 이러한 비율을 유지하려면 기존 타이어를 단순히 확대하는 대신 재료 특성, 구조 두께(Structural Thickness), 공기압(Inflation Pressure)을 변경해야 할 수 있다.

접촉압력 척도화(Contact Pressure Scaling)는 실험실 시험 결과(Laboratory Test Results)를 대형 차량으로 이전할 때 특히 중요하다. 지면압력은 공칭 휠 치수(Nominal Wheel Dimensions)만이 아니라 실제 접촉면적(Actual Contact Area)에 따라 결정된다. 공기압 타이어(Pneumatic Tire)는 공기압과 수직하중에 따라 접촉 형상이 달라지며, 솔리드 휠(Solid Wheel)은 재료 변형(Material Deformation)을 통해 반응한다. 평균 압력(Average Pressure)이 비슷하더라도 동일한 압력 분포(Pressure Distribution)가 보장되는 것은 아니므로, 접촉 형상과 국부 응력(Local Stress)을 추가 변수로 고려해야 한다.

연약지형 이동성(Soft-Terrain Mobility)에서는 토양 강도(Soil Strength), 압력, 침하, 휠 형상(Wheel Geometry)과 관련된 무차원군이 추가된다. 정규화된 침하량(Normalized Sinkage)과 작용 접촉압력(Applied Contact Pressure)을 특성 토양 강도(Characteristic Soil Strength)로 나눈 비율은 하중의 심각도(Loading Severity)를 설명하는 데 도움이 된다. 토양 점착력(Soil Cohesion), 내부마찰각(Friction Angle), 압력--침하 매개변수(Pressure--Sinkage Parameters)는 선택한 구성 모델(Constitutive Model)에 따라 고려해야 한다. 일부 경험적 토양 매개변수(Empirical Soil Parameters)는 모델 공식(Model Formulation)에 따라 차원이 달라지므로 신중한 차원 검증이 필요하다.

슬립률(Slip Ratio)은 이미 무차원량(Dimensionless Quantity)이므로 종방향 휠 거동(Longitudinal Wheel Behavior)을 비교하는 데 편리한 변수이다. 슬립각(Slip Angle)도 라디안(Radian)으로 표현하면 무차원량이다. 그러나 동일한 슬립률이 동일한 견인력을 보장하지는 않는다. 타이어 구조(Tire Construction), 하중 조건, 지형 특성, 속도가 힘 생성(Force Generation)에 영향을 미치기 때문이다. 따라서 상사성 연구(Similarity Studies)에서는 운동학적 상사성(Kinematic Similarity)에만 의존하지 않고 슬립과 함께 정규화된 힘 응답(Normalized Force Response)을 비교해야 한다.

구름저항(Rolling Resistance)은 저항력(Resistance Force)을 수직하중으로 나눈 무차원 비율로 표현할 수 있다. 이 값은 서로 다른 하중 조건에서 작동하는 휠을 비교할 수 있도록 하지만, 속도, 온도, 공기압, 지형에 따라 달라질 수 있다. 변형 손실(Deformation Losses)이 중요한 경우에는 강성(Stiffness), 특성 주파수(Characteristic Frequency), 재료 감쇠(Material Damping)와 관련된 추가 비율이 필요할 수 있다. 하나의 계수(Coefficient)만으로 모든 척도 효과(Scaling Effects)를 설명할 수는 없다.

실험적 척도화(Experimental Scaling)에서는 제어 가능한 변수(Controlled Variables)와 시제품(Prototypes) 사이에서 피할 수 없는 차이를 구분해야 한다. 소형 로봇 시험 플랫폼(Small Robotic Test Platform)은 장애물 높이 비율(Obstacle-Height Ratio)을 재현할 수 있지만, 지면압력이나 서스펜션 동역학(Suspension Dynamics)은 재현하지 못할 수 있다. 이러한 시험은 기하학적 경향(Geometric Trends)을 검증할 수 있지만 실물 크기의 견인 성능(Full-Scale Traction Performance)을 입증하지는 못한다. 시험 보고서(Test Report)에는 어떤 무차원군이 일치했는지, 어떤 무차원군이 일치하지 않았는지, 그리고 이러한 차이가 결과 해석(Interpretation)에 어떤 한계를 부여하는지를 명시해야 한다.

척도 법칙은 그 가정(Assumptions)과 적용 범위(Applicable Ranges)가 명확하게 제시될 때 가장 유용하다. 기하학적 척도화(Geometric Scaling), 강체 동역학(Rigid-Body Dynamics), 타이어 변형, 토양역학(Soil Mechanics)은 서로 다른 상사성 조건을 요구하며, 이러한 조건을 항상 동시에 만족시킬 수 있는 것은 아니다. 차원해석을 측정 데이터(Measured Data) 및 검증된 모델(Validated Models)과 결합하면 엔지니어는 휠 구성(Wheel Configurations)을 비교하고 지배 변수(Dominant Variables)를 식별하며, 서로 다른 차량 크기(Vehicle Sizes)와 지형 조건(Terrain Conditions)에 대해 타당한 예측(Defensible Predictions)을 수행할 수 있다.
