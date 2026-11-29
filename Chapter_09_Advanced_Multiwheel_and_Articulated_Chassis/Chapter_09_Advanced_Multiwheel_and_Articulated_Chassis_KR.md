**Volume 12. Terrain Conditions and Wheel Ground Mechanics**

# 09. Advanced Multiwheel and Articulated Chassis

## 09.01 Rocker Bogie Suspension and Obstacle Negotiation

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

로커-보기 서스펜션(Rocker-Bogie Suspension)은 불규칙한 지형(Irregular Terrain)에서 운행하는 다륜 차량(Multiwheel Vehicle)의 장애물 극복 능력(Obstacle Negotiation Capability)을 향상시키기 위해 개발된 수동형 기계 구조(Passive Mechanical Architecture)이다. 이 시스템은 상호 연결된 로커 암(Rocker Arm)과 보기 링크(Bogie Link)를 이용하여 지면 높이 차이에 적응하면서 여러 바퀴의 접지 상태(Ground Contact)를 유지한다. 기존 스프링 기반 서스펜션(Spring-Based Suspension)과 달리 주요 기능은 탄성 충격 흡수(Elastic Shock Absorption)가 아니라 기하학적 관절 운동(Geometric Articulation)과 하중 재분배(Load Redistribution)에 있다.

일반적인 6륜 로커-보기 구조(Six-Wheel Rocker-Bogie Configuration)는 두 개의 주요 로커 어셈블리(Rocker Assembly)로 구성되며, 각각은 두 개의 바퀴를 지지하는 작은 보기(Bogie)와 연결된다. 나머지 바퀴는 로커 구조에 장착되어 차량 양쪽에 각각 세 개의 바퀴 접지 위치(Wheel Contact Position)를 형성한다. 로커 어셈블리는 일반적으로 차동 기구(Differential Mechanism)를 통해 연결되며, 이 기구는 양쪽 로커의 각도 운동(Angular Motion)을 조정하고 비대칭 지형 주행(Asymmetric Terrain Traversal) 중 과도한 차체 기울기를 줄인다.

로커(Rocker)는 차량 본체와 바퀴 지지 구조(Wheel-Supporting Structure)를 연결하는 주요 관절 부재(Articulated Member)이다. 로커의 회전은 앞바퀴가 장애물을 올라가는 동안 다른 바퀴들이 차량을 계속 지지하도록 한다. 보기(Bogie)는 추가적인 수동 관절 자유도(Passive Articulation Degree of Freedom)를 제공하여 두 바퀴가 서로 다른 지면 높이에 적응하도록 한다. 이러한 기구의 결합은 독립적으로 구동되는 서스펜션 관절(Actuated Suspension Joint) 없이 지형 적응(Terrain Adaptation)을 가능하게 한다.

장애물 극복(Obstacle Negotiation)은 선행 바퀴(Leading Wheel)가 계단, 암석 또는 돌출된 지면과 접촉하면서 시작된다. 접촉력(Contact Force)은 바퀴와 로커 관절에 대한 모멘트(Moment)를 발생시켜 서스펜션 구성(Suspension Configuration)을 변화시킨다. 선행 바퀴가 상승하면 로커가 회전하면서 차량 하중의 일부를 나머지 지지 바퀴(Supporting Wheel)로 전달한다. 성공적인 전진은 사용 가능한 바퀴 토크(Wheel Torque), 견인력(Traction), 장애물 형상(Obstacle Geometry), 그리고 변화된 서스펜션 구성에 의해 결정된다.

로커-보기 기구(Rocker-Bogie Mechanism)는 동일한 수준의 하중 조건에서 단일 바퀴(Isolated Wheel)의 등판 능력(Climbing Capability)을 초과하는 장애물을 극복할 때 중요한 이점을 제공한다. 여러 구동 바퀴(Driven Wheel)가 추진력(Propulsion)에 기여하는 동안 관절 구조(Articulated Structure)는 접촉력의 방향과 크기를 변화시킬 수 있다. 그러나 서스펜션이 기하학적 한계(Geometric Limit)나 견인력 한계(Traction Limit)를 제거하는 것은 아니며, 장애물 높이만으로 차량의 통과 가능 여부를 판단할 수는 없다.

좌우 로커 어셈블리 사이의 차동 연결 기구(Differential Linkage)는 차체 자세 관리(Chassis Attitude Management)에서 특히 중요하다. 일반적인 연동 구조(Coupled Configuration)에서는 서로 반대 방향으로 회전하는 로커가 지면 높이 차이를 부분적으로 보상하여 비연동 구조(Uncoupled Configuration)에 비해 차체 롤(Body Roll)을 줄일 수 있다. 이러한 기구는 수동 지형 적응 능력을 향상시키지만, 차체의 수평 자세를 항상 보장하거나 극단적인 하중 조건에서 전복(Tipping)을 방지하지는 못한다.

바퀴 접지 연속성(Wheel Contact Continuity)은 로커-보기 서스펜션의 주요 공학적 목표 중 하나이다. 여러 바퀴의 접지를 유지하면 차량을 지지하고 추진력을 발생시킬 수 있는 지점이 증가한다. 그러나 물리적 접촉(Physical Contact)이 반드시 유효한 견인력(Useful Traction)을 의미하는 것은 아니다. 개별 바퀴의 수직 하중(Normal Force)이 매우 작아질 수 있기 때문이다. 따라서 엔지니어는 기하학적 접지 연속성(Geometric Contact Continuity)과 실질적인 하중 지지 접촉(Load-Bearing Contact), 그리고 활용 가능한 종방향 힘(Longitudinal Force Generation)을 구분해야 한다.

수직 바퀴 하중(Vertical Wheel Load)의 분포는 서스펜션이 관절 운동을 수행하는 동안 지속적으로 변화한다. 평탄한 지형(Level Terrain)에서 하중 분담(Load Sharing)은 차체 형상(Chassis Geometry), 무게중심 위치(Center of Gravity Position), 관절 구속 조건(Joint Constraint), 구조적 유연성(Structural Compliance)에 따라 결정된다. 장애물 등반 중에는 특정 바퀴가 상당히 큰 하중을 일시적으로 지지하는 반면 다른 바퀴의 하중은 감소할 수 있다. 정확한 평가를 위해서는 모든 바퀴에 동일한 하중이 작용한다고 가정하기보다 연성 평형 조건(Coupled Equilibrium Conditions)을 해석해야 한다.

준정적 해석(Quasi-Static Analysis)은 비교적 낮은 속도로 험난한 지형을 통과하도록 설계된 로커-보기 차량에 적합한 경우가 많다. 이 가정에서는 관성 효과(Inertial Effect)가 중력(Gravitational Force)과 접촉력(Contact Force)에 비해 작다고 간주한다. 서스펜션 구성은 힘 평형(Force Equilibrium), 모멘트 평형(Moment Equilibrium), 기하학적 구속 조건(Geometric Constraint)을 통해 평가할 수 있다. 이러한 접근법은 장애물을 점진적으로 등반하는 동안 관절 반력(Joint Reaction), 바퀴 하중(Wheel Load), 요구 구동 토크(Required Driving Torque)를 추정하는 데 유용하다.

로커와 보기 링크의 기하학적 설계(Geometric Design)는 차량이 지면 높이 변화에 어떻게 반응하는지를 결정한다. 주요 설계 변수(Design Parameter)에는 로커 길이(Rocker Length), 보기 길이(Bogie Length), 회전축 위치(Pivot Location), 바퀴 간격(Wheel Spacing), 바퀴 반경(Wheel Radius), 차체 장착 높이(Chassis Mounting Height)가 포함된다. 이러한 치수는 장애물 접촉(Obstacle Engagement), 지상고(Ground Clearance), 하중 재분배, 관절 운동 한계(Articulation Limit)에 영향을 준다. 따라서 기존 차량의 일반적인 비율에만 의존하지 않고 목표 지형(Target Terrain)을 고려하여 선정해야 한다.

바퀴 직경(Wheel Diameter)은 고급 관절 구조(Advanced Articulation)를 적용하더라도 여전히 기본적인 제약 조건(Fundamental Constraint)이다. 일반적으로 큰 바퀴는 동일한 수직 단차(Vertical Step)를 오를 때 기하학적 저항(Geometric Resistance)이 작으며, 작은 바퀴는 서스펜션 형상과 추진력의 추가적인 지원이 필요하다. 로커-보기 관절 운동은 장애물 등반 과정(Climbing Sequence)을 개선할 수 있지만, 부족한 바퀴 반경, 불충분한 토크 또는 불리한 장애물 접촉 조건을 완전히 보상하지는 못한다.

바퀴의 장애물 접촉 순서(Wheel Engagement Sequence)는 장애물 극복 성능에 큰 영향을 미친다. 선행 바퀴가 장애물 상단에 도달하면 보기와 로커의 방향이 점진적으로 변화하여 후속 바퀴들이 서로 다른 기계적 구성(Mechanical Configuration)에서 동일한 장애물에 접근하게 된다. 중간 바퀴(Middle Wheel)와 후륜(Rear Wheel)은 서로 다른 수직 하중과 유효 등반 조건(Effective Climbing Condition)을 경험할 수 있다. 따라서 앞바퀴의 성공적인 상승이 차량 전체의 장애물 통과 성공을 보장하지는 않는다.

여러 바퀴를 독립적으로 구동하는 경우 견인력 관리(Traction Management)가 특히 중요해진다. 사용 가능한 견인력은 수직 하중과 노면 특성(Surface Property)에 따라 달라지므로 모든 바퀴에 동일한 토크를 적용하면 불필요한 슬립(Slip)이 발생할 수 있다. 하중이 작은 바퀴는 공회전(Wheel Spin)하는 반면 하중이 큰 바퀴는 토크 부족 상태(Torque-Limited Condition)에 놓일 수 있다. 협조 바퀴 제어(Coordinated Wheel Control)는 동일 토크 분배에 의존하지 않고 접촉 조건에 맞게 구동력을 조정하여 추진 효율(Propulsion Efficiency)을 향상시킬 수 있다.

수동 관절 구조(Passive Articulation)는 관절 마찰(Joint Friction), 베어링 선정(Bearing Selection), 백래시(Backlash), 구조 강성(Structural Stiffness)과 관련된 추가적인 기계 설계 고려사항을 발생시킨다. 과도한 회전축 마찰(Pivot Friction)은 서스펜션이 지형 불규칙성에 부드럽게 반응하는 것을 방해하며, 지나치게 큰 유격(Clearance)은 위치 오차(Positioning Error)와 충격 하중(Impact Load)을 유발할 수 있다. 설계자는 낮은 관절 운동 저항(Articulation Resistance)과 충분한 구조 강도(Structural Strength), 내구성(Durability), 야외 오염 환경에 대한 저항성을 균형 있게 확보해야 한다.

로커-보기 서스펜션은 본질적으로 기존의 충격 흡수 서스펜션(Shock-Absorbing Suspension)과 동일하지 않다. 수동 링크(Passive Link)는 지형 형상에 적응하지만 빠른 수직 교란(Vertical Disturbance)에 대한 자체 감쇠 능력(Intrinsic Damping)은 일반적으로 제한적이다. 높은 주행 속도에서는 충격으로 인해 상당한 차체 가속도(Chassis Acceleration)와 일시적인 바퀴 하중 감소(Wheel Unloading)가 발생할 수 있다. 따라서 고속 운행이 필요한 응용 분야에서는 추가적인 탄성 요소(Compliant Element), 감쇠 기구(Damping Mechanism), 능동 제어 전략(Active Control Strategy)이 필요할 수 있다.

차량 안정성(Vehicle Stability)은 로커-보기 관절 운동의 전체 범위에서 평가해야 한다. 바퀴 위치와 접촉 조건이 변화함에 따라 지지 다각형(Support Polygon)도 달라지며, 장애물 극복 중 무게중심 투영점(Center-of-Gravity Projection)이 지지 다각형의 경계에 접근할 수 있다. 낮은 무게중심(Low Center of Gravity), 적절한 윤거(Track Width), 제어된 탑재 하중 배치(Payload Placement)는 안정성 여유(Stability Margin)를 향상시킨다. 그러나 유리한 정적 형상(Static Geometry)만으로 급격한 기동 중 발생하는 동적 전복 위험(Dynamic Rollover Risk)을 제거할 수는 없다.

횡경사 주행(Side-Slope Traversal)은 좌우 로커 어셈블리가 상당히 다른 각도 위치(Angular Position)를 가질 수 있기 때문에 추가적인 어려움을 발생시킨다. 차동 기구는 일정 수준의 지형 비대칭(Terrain Asymmetry)을 수용할 수 있지만, 횡방향 하중 이동(Lateral Load Transfer)은 여전히 경사면 위쪽 바퀴(Uphill Wheel)의 수직 하중을 감소시킬 수 있다. 경사각(Slope Angle), 바퀴 간격, 서스펜션 관절 운동, 탑재 하중 위치의 복합적인 영향이 최종 안정성 여유와 사용 가능한 횡방향 견인력(Lateral Traction)을 결정한다.

연약 지형(Soft Terrain)은 단단한 장애물 등반(Rigid Obstacle Climbing)과는 다른 제약 조건을 발생시킨다. 모래(Sand), 진흙(Mud), 약한 지반(Weak Soil)에서는 바퀴 침하(Wheel Sinkage)가 접촉 형상을 변화시키고 주행 저항(Motion Resistance)을 증가시킨다. 로커-보기 관절 구조가 불규칙한 지면과의 접촉을 유지할 수 있더라도 과도한 침하나 지반 파괴(Soil Failure)를 본질적으로 방지하지는 못한다. 타이어 폭(Tire Width), 접촉 압력(Contact Pressure), 트레드 설계(Tread Design), 토양 전단 강도(Soil Shear Strength)는 여전히 이동 성능(Mobility Performance)을 결정하는 핵심 요소이다.

기계 구조(Mechanical Architecture)는 회전 주행 특성(Turning Behavior)에도 영향을 준다. 6륜 로커-보기 차량은 차동 조향(Differential Steering)이나 스키드 조향(Skid Steering)을 사용하는 경우가 많으며, 이러한 방식은 회전 중 타이어의 횡방향 변형(Lateral Tire Deformation) 또는 지면 슬립(Ground Slip)을 필요로 한다. 이에 따른 회전 저항(Turning Resistance)은 축간거리(Wheelbase), 윤거, 접촉 하중(Contact Load), 지형 특성(Terrain Property)에 따라 달라진다. 서스펜션 관절 운동은 회전 중 개별 바퀴 하중을 변화시켜 모터 토크와 구조 관절에 추가적인 요구 조건을 발생시킬 수 있다.

공학적 평가(Engineering Evaluation)에는 기하학적 시뮬레이션(Geometric Simulation)과 다물체 기계 해석(Multibody Mechanical Analysis)이 모두 포함되어야 한다. 운동학 모델(Kinematic Model)은 실현 가능한 관절 구성을 확인하고 간섭(Interference)이나 관절 한계 조건(Joint-Limit Condition)을 식별한다. 준정적 모델(Quasi-Static Model)은 접촉 반력(Contact Reaction)과 등반 요구 조건을 추정하며, 동역학 모델(Dynamic Model)은 과도 하중(Transient Load)과 차체 운동(Body Motion)을 분석한다. 이러한 상호 보완적 방법은 기하학적 실현 가능성(Geometric Feasibility)과 실제 이동 성능(Practical Mobility Performance)을 구분하도록 한다.

물리적 검증(Physical Validation)은 통제된 조건에서 대표적인 지형 장애물(Terrain Obstacle)을 재현해야 한다. 단차 높이(Step Height), 장애물 간격(Obstacle Spacing), 노면 마찰(Surface Friction), 접근각(Approach Angle), 탑재 하중(Payload), 통과 속도(Traversal Speed)를 각 시험에서 기록해야 한다. 바퀴 토크, 모터 전류(Motor Current), 관절 각도(Joint Angle), 차체 자세(Chassis Attitude), 바퀴 슬립(Wheel Slip)을 측정하면 실제 성능에 대한 실증 자료(Empirical Evidence)를 확보할 수 있다. 작은 접촉 조건 차이도 통과 결과를 변화시킬 수 있으므로 반복 시험(Repeated Trial)이 필요하다.

종합적인 로커-보기 설계 과정(Rocker-Bogie Design Process)은 궁극적으로 장애물 극복 능력(Obstacle Capability), 구조적 복잡성(Structural Complexity), 추진 요구 조건(Propulsion Requirement), 안정성(Stability), 운용 속도(Operational Speed) 사이의 균형을 추구한다. 이 구조의 가장 큰 장점은 수동 기계적 적응(Passive Mechanical Adaptation)을 통해 불규칙한 지형에서도 유효한 바퀴-지면 상호작용(Wheel-Ground Interaction)을 유지할 수 있다는 점이다. 성공적인 구현을 위해서는 바퀴 형상(Wheel Geometry), 관절형 하중 전달 경로(Articulated Load Path), 견인력 제어(Traction Control), 실험적으로 검증된 운용 한계(Experimentally Verified Operating Limit)를 통합적으로 고려해야 한다.

## 09.02 Articulated Chassis and Passive Joints

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

관절형 차체(Articulated Chassis)는 여러 개의 상호 연결된 강체(Rigid Body) 또는 반강체(Semi-Rigid Body) 구간으로 구성되며, 기계적 관절(Mechanical Joint)을 통해 각 구간이 서로 상대 운동(Relative Motion)을 수행할 수 있는 차량 구조이다. 이러한 구성은 차체 전체가 기하학적으로 강체 상태를 유지하지 않아도 이동 로봇(Mobile Robot)이 불규칙한 지형에 적응할 수 있도록 한다. 수동 관절(Passive Joint)은 지속적인 액추에이터 명령(Actuator Command)이 아니라 외력(External Force), 중력(Gravity), 접촉 반력(Contact Reaction)에 의해 상대 운동을 발생시켜 지형 적응성(Terrain Adaptability)을 향상시킨다.

기존의 강체 차체(Rigid Chassis)와 달리 관절형 플랫폼(Articulated Platform)은 개별 바퀴가 서로 다른 지면 높이를 만날 때 기하학적 구성(Geometric Configuration)을 재조정할 수 있다. 이 과정에서 차체 구간 사이의 구조적 연결을 유지하면서 바퀴 위치(Wheel Position), 접촉각(Contact Angle), 하중 전달 경로(Load Path)가 변화한다. 이러한 능력은 암석, 건설 잔해(Construction Debris), 농업용 지면(Agricultural Surface), 불규칙한 산업 환경(Irregular Industrial Environment)을 주행하는 실외 자율이동로봇(Outdoor Autonomous Mobile Robot)에 특히 유용하다.

수동 관절 구조(Passive Articulation)는 일반적으로 회전 관절(Revolute Joint), 피벗 축(Pivot Shaft), 구면 관절(Spherical Joint), 기계적 링크 기구(Mechanical Linkage)를 이용하여 구현된다. 회전 관절은 정의된 축을 중심으로 회전을 허용하며, 구면 관절은 여러 회전 자유도(Rotational Degree of Freedom)를 제공한다. 링크 기구는 연결된 여러 구성 요소가 미리 정의된 기하학적 관계(Geometric Relationship)에 따라 움직이도록 제한할 수 있다. 적절한 관절 구성(Joint Configuration)은 지형 요구 조건(Terrain Requirement), 구조 하중(Structural Loading), 배치 제약 조건(Packaging Constraint), 목표 차체 거동(Desired Chassis Behavior)에 따라 결정된다.

관절 자유도(Articulation Degree of Freedom)의 수와 방향은 차량이 지형 형상(Terrain Geometry)에 얼마나 효과적으로 적응할 수 있는지를 결정한다. 피치 관절 운동(Pitch Articulation)은 종방향 높이 차이(Longitudinal Elevation Difference)에 대응하고, 롤 관절 운동(Roll Articulation)은 횡방향 높이 변화(Lateral Height Variation)에 반응하며, 요 관절 운동(Yaw Articulation)은 차체 구간 사이의 상대적인 진행 방향 변화(Relative Heading Change)를 허용한다. 이러한 운동은 각각 지면 접촉(Ground Contact), 차량 안정성(Vehicle Stability), 조향 거동(Steering Behavior)에 서로 다른 영향을 미치므로 구분하여 평가해야 한다.

수동 관절(Passive Joint)은 독립적으로 제어된 운동(Controlled Motion)을 발생시키지 않는다. 대신 관절 위치(Joint Position)는 중력(Gravitational Force), 바퀴-지면 반력(Wheel-Ground Reaction), 관절 마찰(Joint Friction), 기계적 구속 조건(Mechanical Constraint)의 평형에 의해 결정된다. 바퀴가 높은 장애물(Elevated Obstacle)에 접촉하면 발생한 접촉력(Contact Force)이 관절형 차체 구간(Articulated Chassis Segment)을 회전시킬 수 있다. 이러한 운동은 인접 바퀴의 구성을 변화시켜 관절 각도(Joint Angle)를 직접 명령하지 않고도 지형의 불규칙성에 적응하도록 한다.

관절형 차체 구조(Articulated Chassis Architecture)는 기계적 구성(Mechanical Organization)에 따라 분류할 수 있다. 대표적인 구조에는 중앙 관절형 프레임(Centrally Articulated Frame), 전후 분할형 차체(Front-Rear Segmented Chassis), 로커 연결형 플랫폼(Rocker-Linked Platform), 탠덤 보기 구조(Tandem Bogie Structure), 다중 구간 로봇 차량(Multi-Section Robotic Vehicle)이 포함된다. 일부 설계는 하나의 중앙 피벗(Central Pivot)을 사용하지만, 다른 설계는 바퀴 지지 구조(Wheel-Supporting Structure) 전체에 여러 관절을 분산 배치한다. 각 구성은 서로 다른 이동 특성(Mobility Characteristic)과 기계적 복잡성(Mechanical Complexity)을 가진다.

중앙 관절 구조(Central Articulation)는 차량 중앙 부근에 위치한 관절을 통해 두 차체 구간을 연결한다. 기구 구성에 따라 이 연결부는 요(Yaw), 롤(Roll), 피치(Pitch) 또는 이들의 복합 운동을 허용할 수 있다. 요 관절 운동(Yaw Articulation)은 조향 기능(Steering Capability)을 제공할 수 있으며, 롤 관절 운동(Roll Articulation)은 전후 차체 구간이 서로 다른 횡방향 지형 경사(Lateral Terrain Inclination)에 적응하도록 한다. 이러한 기능은 서로 다른 기계적 구속 조건을 필요로 하므로 동일한 기능으로 취급해서는 안 된다.

수동 롤 관절 운동(Passive Roll Articulation)은 차량 양쪽 바퀴가 서로 다른 노면 높이(Surface Elevation)를 만날 때 특히 유용하다. 적절한 관절은 차체 구간 사이의 상대 회전(Relative Rotation)을 허용하여 특정 바퀴의 하중 감소(Wheel Unloading)를 유발할 수 있는 기하학적 불일치(Geometric Incompatibility)를 줄인다. 그러나 관절 운동만으로 균일한 바퀴 하중(Uniform Wheel Loading)이 보장되지는 않는다. 실제 수직 하중(Normal Force)은 차량 질량 분포(Vehicle Mass Distribution), 관절 형상(Joint Geometry), 접촉 강성(Contact Stiffness), 전체 기계 시스템의 평형(Equilibrium)에 따라 결정된다.

피치 관절 운동(Pitch Articulation)은 연결된 차체 구간이 서로 다른 종방향 경사(Longitudinal Inclination)를 갖도록 한다. 이러한 능력은 능선(Crest), 함몰 지형(Depression), 경사로(Ramp), 불규칙한 장애물(Uneven Obstacle)을 통과할 때 바퀴 접지(Wheel Contact)를 개선할 수 있다. 상대 피치각(Relative Pitch Angle)은 지상고(Ground Clearance), 접근 형상(Approach Geometry), 차량 무게중심(Center of Gravity)의 위치에 영향을 준다. 과도한 관절 운동은 구조적 간섭(Structural Interference)이나 불리한 안정성 조건(Unfavorable Stability Condition)을 발생시킬 수 있으므로 기계적 운동 범위 제한(Mechanical Travel Limit)이 필수적이다.

관절 운동(Articulation)과 바퀴-지면 접촉(Wheel-Ground Contact)의 관계는 기하학적 구속 조건(Geometric Constraint)과 힘 평형(Force Equilibrium)에 의해 결정된다. 차체 구간이 회전하면 차량 기준 좌표계(Vehicle Reference Frame)에 대한 바퀴 위치가 변화한다. 이러한 변화는 지지 다각형(Support Polygon)과 접촉력 분포(Contact Force Distribution)를 변경한다. 적절하게 설계된 관절 기구(Articulated Mechanism)는 더 넓은 지형 형상 범위에서 유효 접촉(Useful Contact)을 유지할 수 있지만, 일부 바퀴에서는 여전히 수직 하중이 감소할 수 있다.

관절 배치(Joint Placement)는 관절형 차량(Articulated Vehicle)의 기계적 거동에 큰 영향을 미친다. 차체 중앙에 위치한 피벗(Pivot)은 차축(Axle)이나 바퀴 어셈블리(Wheel Assembly) 근처에 위치한 피벗과 서로 다른 운동 특성(Motion Characteristic) 및 하중 전달 특성(Load-Transfer Characteristic)을 발생시킨다. 관절 높이(Joint Height) 역시 접촉력과 관절 모멘트(Articulation Moment)의 관계에 영향을 준다. 따라서 설계자는 피벗 좌표(Pivot Coordinate)를 축간거리(Wheelbase), 윤거(Track Width), 지상고(Ground Clearance), 무게중심 위치(Center-of-Gravity Location)와 함께 평가해야 한다.

수동 관절 구조(Passive Articulation)는 관절 베어링(Joint Bearing), 축(Shaft), 장착 브래킷(Mounting Bracket), 연결 부재(Connecting Member)를 통한 추가적인 하중 전달 경로(Load Path)를 형성한다. 이러한 구성 요소는 수직 반력(Vertical Reaction), 종방향 견인력(Longitudinal Traction Force), 횡방향 선회 하중(Lateral Cornering Load), 비틀림 모멘트(Torsional Moment)를 견뎌야 한다. 장애물 극복(Obstacle Negotiation) 중에는 이러한 하중이 크게 변화할 수 있다. 따라서 구조 설계(Structural Design)는 개별 힘 성분(Force Component)을 독립적으로 평가하기보다 복합 하중 조건(Combined Loading Condition)을 고려해야 한다.

관절 마찰(Joint Friction)은 수동 기구(Passive Mechanism)가 외부에서 발생하는 힘에 의존하여 움직이기 때문에 중요한 설계 변수이다. 과도한 마찰은 관절이 작은 지형 교란(Terrain Disturbance)에 반응하는 것을 방해하여 의도하지 않은 바퀴 하중 감소(Wheel Unloading)나 차체 비틀림(Chassis Twisting)을 발생시킬 수 있다. 반대로 저항이 지나치게 작으면 과도 하중(Transient Loading)에서 빠른 관절 운동이 발생할 수 있다. 적절한 베어링 선정(Bearing Selection), 윤활(Lubrication), 밀봉(Sealing), 기계적 감쇠(Mechanical Damping)는 예측 가능한 관절 거동(Predictable Joint Behavior)을 향상시킨다.

백래시(Backlash)와 기계적 유격(Mechanical Clearance)은 관절 운동의 정확성(Articulation Accuracy)과 내구성(Durability)에 영향을 미친다. 과도한 유격은 특히 후진(Reversing)이나 장애물 통과(Obstacle Traversal) 중 전달되는 힘의 방향이 바뀔 때 충격 하중(Impact Loading)을 발생시킬 수 있다. 반복적인 충격은 베어링 마모(Bearing Wear)와 구조 피로(Structural Fatigue)를 가속할 수 있다. 엄격한 공차(Tight Tolerance)는 제어되지 않는 움직임을 줄이지만, 제조 편차(Manufacturing Variation), 열팽창(Thermal Expansion), 오염(Contamination)을 수용하면서 기계적 걸림(Binding)을 방지할 수 있어야 한다.

관절 운동 한계(Articulation Limit)는 차체 구간 사이의 과도한 상대 운동(Relative Motion)을 방지하기 위해 필요하다. 기계적 스토퍼(Mechanical Stop)는 허용 관절 각도(Allowable Joint Angle)를 정의하고 케이블, 구조 부재, 인접 구성 요소를 간섭으로부터 보호한다. 그러나 강체 스토퍼(Rigid Stop)와의 급격한 접촉은 상당한 충격력(Impact Force)을 발생시킬 수 있다. 설계에는 필요한 운동 범위(Range of Motion)를 유지하면서 과도 하중을 줄이기 위한 탄성 엔드 스토퍼(Compliant End Stop)나 감쇠 요소(Damping Element)를 포함할 수 있다.

관절형 차체 형상(Articulated Chassis Geometry)은 동력 전달(Power Transmission)과 전기적 통합(Electrical Integration)도 고려해야 한다. 케이블(Cable), 유압 라인(Hydraulic Line), 통신 하네스(Communication Harness), 기계식 구동계(Mechanical Drivetrain)는 움직이는 관절을 가로질러 배치될 수 있다. 이러한 배선과 배관은 과도한 굽힘(Bending), 인장(Tension), 마모(Abrasion) 없이 전체 관절 운동 범위(Articulation Envelope)를 수용해야 한다. 유연한 케이블 캐리어(Flexible Cable Carrier), 회전 인터페이스(Rotary Interface), 보호 배선 경로(Protected Routing Channel)는 반복적인 관절 운동에 노출되는 차량의 신뢰성(Reliability)을 향상시킬 수 있다.

차체에 수동 자유도(Passive Degree of Freedom)가 존재하면 차량 안정성(Vehicle Stability)은 더욱 복잡해진다. 차체 구간 사이의 상대 운동은 지지되는 질량의 위치(Supported Mass Position)를 변화시키며 유효 지지 형상(Effective Support Geometry)을 수정할 수 있다. 바퀴 접지를 유지하는 구성이라도 무게중심 투영점(Center-of-Gravity Projection)이 지지 경계(Support Boundary)에 접근하면 전복 조건(Rollover Condition)에 가까워질 수 있다. 따라서 안정성 해석(Stability Analysis)에는 관절 운동과 탑재 하중 분포(Payload Distribution)를 포함해야 한다.

횡경사 운행(Side-Slope Operation)은 관절형 플랫폼(Articulated Platform)에 특별한 과제를 발생시킨다. 수동 롤 관절(Passive Roll Joint)은 바퀴 그룹(Wheel Group)이 불규칙한 지면에 적응하도록 하지만, 그 결과 형성되는 차체 구성은 횡방향 하중 이동(Lateral Load Transfer)과 차체 기울기(Body Inclination)에 영향을 줄 수 있다. 관절 형상에 따라 관절 운동은 접지 연속성(Contact Continuity)을 개선하는 동시에 특정 전복 형태(Rollover Mode)에 대한 저항을 감소시킬 수 있다. 따라서 설계는 지형 적응(Terrain Accommodation)과 충분한 복원 모멘트(Restoring Moment), 안정성 여유(Stability Margin) 사이의 균형을 확보해야 한다.

운용 속도(Operating Speed)가 증가할수록 동적 거동(Dynamic Behavior)의 중요성이 커진다. 수동 관절은 변화하는 외부 하중(External Load)에 반응하며, 빠른 지형 입력(Terrain Input)은 진동(Oscillation), 충격(Impact), 일시적인 바퀴 하중 재분배(Transient Wheel Force Redistribution)를 발생시킬 수 있다. 충분한 감쇠(Damping)가 없으면 관절형 차체 구간은 장애물 교란(Obstacle Disturbance)이 끝난 이후에도 계속 움직일 수 있다. 따라서 저속 장애물 극복(Slow Obstacle Negotiation)에 최적화된 기구는 더 빠른 실외 운행을 위해 추가적인 동적 안정화 조치(Dynamic Stabilization Measure)가 필요할 수 있다.

운동학 모델링(Kinematic Modeling)은 관절형 차체 구성(Articulated Chassis Configuration)을 평가하기 위한 기초를 제공한다. 각 강체 구간(Rigid Section)은 형상(Geometry)과 기준 좌표계(Reference Frame)로 표현되며, 관절은 허용되는 상대 운동(Permitted Relative Motion)을 정의한다. 구속 방정식(Constraint Equation)은 관절 각도에 따라 바퀴 위치가 어떻게 변화하는지를 설명한다. 이러한 표현은 간극 분석(Clearance Analysis), 지형 적응성 평가(Terrain Conformity Evaluation), 간섭 검출(Interference Detection), 기계적 한계에 접근하는 구성의 식별을 지원한다.

정적 해석(Static Analysis)과 준정적 해석(Quasi-Static Analysis)은 중력 하중(Gravitational Load)과 바퀴-지면 반력(Wheel-Ground Reaction)을 포함하여 기하학적 모델(Geometric Model)을 확장한다. 그 결과 도출되는 평형 방정식(Equilibrium Equation)은 특정 지형 구성(Terrain Configuration)에서 관절 힘(Joint Force), 바퀴 수직 하중(Wheel Normal Load), 안정성 조건(Stability Condition)을 추정할 수 있다. 수동 시스템(Passive System)에서는 관절 운동이 미리 지정된 액추에이터 위치(Prescribed Actuator Position)가 아니라 하중 상태(Loading State)에 따라 결정되므로 관절 각도와 접촉 반력을 함께 계산해야 할 수 있다.

다물체 동역학 시뮬레이션(Multibody Dynamic Simulation)은 관성(Inertia), 충격(Impact), 관절 감쇠(Joint Damping)가 성능에 상당한 영향을 미칠 때 유용하다. 이러한 모델은 정의된 질량(Mass), 관성 특성(Inertia Property), 구속 조건(Constraint), 접촉 특성(Contact Property)을 가진 연결 물체(Connected Body)로 관절형 구간을 표현한다. 시뮬레이션은 장애물 통과 순서(Obstacle Traversal Sequence), 일시적인 바퀴 하중 감소(Transient Wheel Unloading), 관절 스토퍼 충격(Joint-Stop Impact), 차체 가속도(Chassis Acceleration)를 분석할 수 있다. 모델 정확도(Model Accuracy)는 현실적인 접촉 매개변수(Contact Parameter)와 실험적으로 검증된 기계적 특성(Mechanical Property)에 따라 결정된다.

공학적 검증(Engineering Validation)은 대표적인 지형 조건(Representative Terrain Condition)에서 관절 각도(Articulation Angle), 바퀴 접지 거동(Wheel Contact Behavior), 구조 변형률(Structural Strain), 차체 자세(Chassis Attitude)를 측정해야 한다. 시험에는 비대칭 장애물(Asymmetric Obstacle), 종방향 경사로(Longitudinal Ramp), 횡경사(Cross Slope), 강체 지면(Rigid Surface)과 변형 가능한 지면(Deformable Surface) 사이의 전이 구간(Transition)을 포함해야 한다. 반복 시험(Repeated Trial)은 이상화된 해석 모델(Idealized Analytical Model)에서 명확하게 나타나지 않을 수 있는 마찰 관련 이력 현상(Friction-Related Hysteresis), 기계적 걸림(Mechanical Binding), 예상하지 못한 하중 재분배(Unexpected Load Redistribution)를 식별하는 데 도움이 된다.

관절형 차체(Articulated Chassis)의 선정은 궁극적으로 요구 지형 범위(Required Terrain Envelope), 탑재 하중 용량(Payload Capacity), 운용 속도(Operating Speed), 조향 구조(Steering Architecture), 유지보수 제약 조건(Maintenance Constraint)을 반영해야 한다. 수동 관절은 비교적 제한된 구동 복잡성(Actuation Complexity)으로 지형 적응성(Terrain Conformity)을 향상시킬 수 있지만, 추가적인 구조 연결부(Structural Interface)와 안정성 고려사항(Stability Consideration)을 발생시킨다. 성공적인 설계는 관절 형상(Articulation Geometry), 하중 지지 능력(Load-Bearing Capacity), 접촉 역학(Contact Mechanics), 검증된 운용 한계(Validated Operating Limit)를 일관된 이동 구조(Mobility Architecture)로 통합한다.

## 09.03 Independent Wheel Suspension Architecture

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

독립 바퀴 서스펜션(Independent Wheel Suspension)은 각 바퀴가 인접 바퀴의 움직임에 직접적으로 크게 의존하지 않고 차량 차체(Vehicle Chassis)에 대해 수직으로 움직일 수 있도록 하는 기계적 구조(Mechanical Architecture)이다. 강체 차축 구조(Rigid Axle Arrangement)와 달리 개별 바퀴 어셈블리(Wheel Assembly)는 전용 서스펜션 링크(Suspension Link)와 탄성 요소(Compliant Element)를 통해 국부적인 지형 불규칙성(Local Terrain Irregularity)에 대응한다. 이러한 구성은 지형 적응성(Terrain Conformity)을 향상시키고 차체 교란(Body Disturbance)을 줄이며 더욱 일관된 바퀴-지면 접촉(Wheel-Ground Contact)을 지원한다.

독립 서스펜션(Independent Suspension)의 기본적인 목적은 바퀴 변위(Wheel Displacement)가 과도한 차체 운동(Chassis Movement)으로 이어지지 않도록 분리하는 것이다. 하나의 바퀴가 암석, 함몰 지형(Depression), 돌출된 지면(Raised Surface)을 만나면 해당 서스펜션은 반대편 바퀴가 동일한 움직임을 따르도록 강제하지 않고 높이 변화에 대응할 수 있다. 이러한 기계적 독립성(Mechanical Independence)은 차량 전체로 전달되는 지형 교란(Terrain Disturbance)을 감소시키고 불규칙한 지면에서 이동 성능(Mobility Performance)을 향상시킨다.

독립 서스펜션 구조(Independent Suspension Architecture)는 일반적으로 컨트롤 암(Control Arm), 트레일링 암(Trailing Arm), 스윙 암(Swing Arm), 멀티링크 기구(Multi-Link Mechanism)를 사용한다. 각 구조는 바퀴 운동(Wheel Motion)을 정의된 기하학적 경로(Geometric Path)로 제한하면서 발생하는 힘을 차체로 전달한다. 스프링(Spring)과 댐퍼(Damper)를 통합하여 탄성 지지(Elastic Support)와 에너지 소산(Energy Dissipation)을 제공할 수 있다. 선택한 기구는 바퀴 이동 거리(Wheel Travel), 정렬 변화(Alignment Variation), 구조 하중(Structural Loading), 배치 요구 조건(Packaging Requirement)을 결정한다.

더블 위시본 서스펜션(Double-Wishbone Suspension)은 상부 및 하부 컨트롤 암(Upper and Lower Control Arm)을 사용하여 제어된 기하학적 관계(Geometric Relationship)에 따라 바퀴 움직임을 안내한다. 이 구조는 바퀴 정렬(Wheel Alignment)과 서스펜션 운동학(Suspension Kinematics)을 유연하게 설계할 수 있어 까다로운 오프로드 응용 분야(Off-Road Application)에 적합하다. 그러나 여러 관절(Joint), 베어링(Bearing), 장착 지점(Mounting Point)이 필요하므로 기계적 복잡성(Mechanical Complexity)이 증가하며 세심한 구조 설계(Structural Design)가 요구된다.

트레일링 암 서스펜션(Trailing-Arm Suspension)은 차체에 장착된 피벗(Chassis-Mounted Pivot)에서 종방향으로 연장되는 암(Arm)을 통해 바퀴를 지지한다. 바퀴가 수직으로 움직이면 암이 장착 축(Mounting Axis)을 중심으로 회전하여 대략적인 원호 형태의 바퀴 궤적(Arcuate Wheel Trajectory)을 형성한다. 이 구조는 비교적 단순한 구성으로 긴 서스펜션 이동 거리(Suspension Travel)를 제공할 수 있다. 적용 적합성은 설치 공간(Installation Space), 바퀴 정렬 요구 조건(Wheel Alignment Requirement), 차량 하중 특성(Loading Characteristic)에 따라 달라진다.

스윙 암(Swing Arm)과 멀티링크 구성(Multi-Link Configuration)은 독립적인 바퀴 안내(Wheel Guidance)를 구현하는 대안적인 방법을 제공한다. 스윙 암은 비교적 단순한 기계적 관절 운동(Mechanical Articulation)을 제공하는 반면, 멀티링크 시스템(Multi-Link System)은 바퀴 운동과 정렬의 여러 특성을 독립적으로 조정할 수 있다. 이러한 장점에는 관절 수(Joint Count), 구조 강성(Structural Stiffness), 유지보수 접근성(Maintenance Accessibility), 제조 공차(Manufacturing Tolerance)에 관한 서로 다른 절충 관계(Tradeoff)가 수반된다.

서스펜션 이동 거리(Suspension Travel)는 기준 위치(Nominal Position)에 대한 바퀴의 허용 수직 이동 범위(Allowable Vertical Movement)를 정의한다. 압축 이동 거리(Compression Travel)는 바퀴의 상향 변위(Upward Wheel Displacement)를 수용하며, 리바운드 이동 거리(Rebound Travel)는 지면 함몰부로 바퀴가 하향 확장(Downward Extension)되는 것을 허용한다. 충분한 이동 거리는 불규칙한 지면에서 접지 상태(Ground Contact)를 유지하는 데 도움이 된다. 그러나 지나치게 큰 이동 거리는 차체 높이(Chassis Height), 관절 하중(Joint Loading), 배치 난이도(Packaging Difficulty), 기계적 간섭(Mechanical Interference) 위험을 증가시킬 수 있다.

스프링 강성(Spring Stiffness)은 수직 하중(Vertical Loading)에 대한 서스펜션 변위(Suspension Displacement)의 반응을 결정한다. 상대적으로 부드러운 스프링(Soft Spring)은 작은 지형 불규칙성에 대한 순응성(Compliance)을 향상시키지만, 무거운 탑재 하중(Heavy Payload)에서는 과도한 차체 운동(Body Motion)이나 바닥 충돌(Bottoming)을 허용할 수 있다. 강성이 높은 스프링(Stiffer Spring)은 더 큰 하중을 지지하고 변위를 제한하지만 차체로 전달되는 교란을 증가시킨다. 따라서 적절한 강성은 차량 질량(Vehicle Mass), 탑재 하중 변화(Payload Variation), 서스펜션 형상(Suspension Geometry), 운용 조건(Operating Condition)에 따라 결정된다.

감쇠(Damping)는 기계적 에너지(Mechanical Energy)를 소산하여 서스펜션 운동의 속도와 지속성을 제어한다. 충분한 감쇠가 없으면 장애물을 통과한 이후에도 서스펜션이 진동(Oscillation)하여 바퀴 하중(Wheel Loading)과 차체 자세(Chassis Attitude)가 반복적으로 변화할 수 있다. 반대로 과도한 감쇠는 빠른 지형 적응(Rapid Terrain Adaptation)을 방해하고 전달 하중(Transmitted Force)을 증가시킬 수 있다. 따라서 압축 감쇠(Compression Damping)와 리바운드 감쇠(Rebound Damping) 특성은 예상되는 지형 입력(Terrain Input)과 차량 속도(Vehicle Speed)에 따라 선정해야 한다.

바퀴 하중 분포(Wheel Load Distribution)는 독립 서스펜션 공학(Independent Suspension Engineering)의 핵심 고려사항이다. 각 바퀴가 독립적으로 움직일 수 있더라도 차체는 질량(Mass)과 구조 강성(Structural Stiffness)을 통해 모든 바퀴 어셈블리를 기계적으로 연결한다. 차량이 피치(Pitch), 롤(Roll), 가속(Acceleration) 또는 장애물 통과(Obstacle Traversal)를 수행하면 수직 힘(Vertical Force)이 재분배된다. 독립 서스펜션은 기하학적 연동(Geometric Coupling)을 줄이지만 바퀴 사이의 동적 하중 이동(Dynamic Load Transfer)을 제거하지는 않는다.

서스펜션 변위(Suspension Displacement)와 바퀴 수직 하중(Wheel Normal Force)의 관계는 사용 가능한 견인력(Available Traction)에 영향을 미친다. 바퀴가 서스펜션 이동 범위(Suspension Travel Range)를 따라 움직이면 스프링 힘(Spring Force), 감쇠력(Damping Force), 링크 형상(Linkage Geometry)이 접촉 하중(Contact Load)에 영향을 준다. 수직 하중이 부족한 바퀴는 지면과 물리적으로 접촉하고 있더라도 유효 추진 능력(Useful Propulsion Capability)을 잃을 수 있다. 따라서 서스펜션 설계는 단순한 접지 연속성(Contact Continuity)이 아니라 유효 견인력(Effective Traction)을 고려해야 한다.

서스펜션 운동학(Suspension Kinematics)은 기구가 관절 운동을 수행할 때 바퀴 위치(Wheel Position)와 방향(Orientation)이 어떻게 변화하는지를 설명한다. 주요 특성에는 캠버 변화(Camber Variation), 토 변화(Toe Variation), 바퀴 중심 궤적(Wheel-Center Trajectory), 유효 윤거 변화(Effective Track Width Variation)가 포함된다. 이러한 요소는 타이어 접촉 조건(Tire Contact Condition), 조향 응답(Steering Response), 구름 저항(Rolling Resistance)에 영향을 미친다. 실외 이동 로봇(Outdoor Mobile Robot)의 경우 서스펜션 형상은 기준 차고(Nominal Ride Height)뿐 아니라 전체 운용 이동 범위(Operating Travel Range)에서 평가해야 한다.

지상고(Ground Clearance)와 서스펜션 이동 거리(Suspension Travel)는 밀접하게 관련되어 있지만 서로 다른 설계 변수(Design Quantity)이다. 지상고는 차량의 손상되기 쉬운 구성 요소(Vulnerable Vehicle Component)와 지면 사이의 거리를 나타내며, 서스펜션 이동 거리는 바퀴의 허용 이동 범위를 나타낸다. 압축(Compression)은 사용 가능한 차체 지상고(Chassis Clearance)를 감소시킬 수 있으며, 리바운드(Rebound)는 장애물 접촉 형상(Obstacle Engagement Geometry)을 변화시킬 수 있다. 암석, 바퀴 자국으로 형성된 홈(Rut), 불규칙한 지면의 통과 가능성(Traversability)을 판단할 때 두 변수를 함께 평가해야 한다.

독립 서스펜션은 다른 바퀴들이 지지 상태를 유지하는 동안 개별 바퀴가 국부적인 장애물(Localized Obstacle)을 넘어 올라갈 수 있도록 하여 장애물 극복(Obstacle Negotiation)을 개선할 수 있다. 그러나 장애물 등반(Obstacle Climbing)은 여전히 바퀴 반경(Wheel Radius), 사용 가능한 구동 토크(Available Driving Torque), 마찰(Friction), 접촉 형상(Contact Geometry)의 제약을 받는다. 바퀴에 충분한 추진력(Propulsion)이 없거나 차체에 구조적 간섭(Structural Interference)이 발생하면 서스펜션 순응성(Suspension Compliance)만으로 수직 단차(Vertical Step)를 극복할 수 없다.

4륜구동(4WD) 및 6륜구동(6WD) 로봇에서 독립 서스펜션은 구동계 통합(Drivetrain Integration)과 관련된 추가적인 고려사항을 발생시킨다. 허브 모터(Hub Motor)는 움직이는 서스펜션 링크를 통한 기계적 동력 전달(Mechanical Power Transmission)을 단순화하지만 비현가 질량(Unsprung Mass)을 증가시킨다. 차체 장착 모터(Chassis-Mounted Motor)는 바퀴와 함께 움직이는 질량을 줄이지만 관절형 구동축(Articulated Shaft), 조인트(Joint) 또는 다른 전달 기구(Transmission Mechanism)가 필요하다. 이러한 구조는 내구성(Durability), 효율(Efficiency), 서스펜션 응답(Suspension Response), 유지보수 복잡성(Maintenance Complexity)에 영향을 준다.

비현가 질량(Unsprung Mass)은 차체에 의해 지지되는 본체(Supported Chassis Body)보다 바퀴와 함께 실질적으로 움직이는 구성 요소의 질량을 의미한다. 과도한 비현가 질량은 바퀴 어셈블리(Wheel Assembly)의 관성(Inertia)을 증가시켜 빠른 지형 변화(Rapid Terrain Variation)를 따라가는 능력을 감소시킬 수 있다. 이러한 영향은 높은 주행 속도(Higher Speed)나 거친 노면(Rough Surface)에서 특히 중요하다. 설계자는 바퀴 장착 모터(Wheel-Mounted Motor), 브레이크(Brake), 감속기(Gearbox), 구조 부품(Structural Component)의 배치를 서스펜션 성능(Suspension Performance)과 균형 있게 결정해야 한다.

다륜 플랫폼(Multiwheel Platform)은 지형 불규칙성이 여러 바퀴에 동시에 영향을 미칠 때 독립 서스펜션의 이점을 얻을 수 있다. 6륜 구성(Six-Wheel Configuration)에서는 개별 서스펜션 장치(Individual Suspension Unit)가 공통 로커(Rocker)나 보기 링크(Bogie Link) 없이 국부적인 높이 차이를 수용할 수 있다. 그러나 바퀴 위치별로 스프링 강성(Spring Stiffness), 초기 하중(Preload), 서스펜션 형상(Suspension Geometry)이 다르면 모든 바퀴에 걸쳐 유효한 하중 분포(Useful Load Distribution)를 유지하기 어려워진다.

서스펜션 형상(Suspension Geometry)은 조향 구조(Steering Architecture)와 조화롭게 설계되어야 한다. 조향 바퀴(Steered Wheel)는 조향 회전(Steering Rotation)과 수직 서스펜션 운동(Vertical Suspension Movement)이 동시에 발생할 때 충분한 간극(Clearance)을 확보해야 한다. 스키드 조향 차량(Skid-Steered Vehicle)은 상당한 횡방향 타이어 힘(Lateral Tire Force)을 발생시키며, 이 힘은 서스펜션 링크와 베어링을 통해 전달된다. 이러한 횡방향 하중(Lateral Load)은 특히 마찰이 높은 노면(High-Friction Surface)에서 탄성 변형(Compliance Deformation), 정렬 변화(Alignment Change), 추가적인 구조 응력(Structural Stress)을 발생시킬 수 있다.

차량 안정성(Vehicle Stability)은 서스펜션 강성(Suspension Stiffness), 감쇠(Damping), 무게중심 위치(Center-of-Gravity Position), 윤거(Track Width)의 복합적인 거동에 따라 결정된다. 선회(Cornering)나 횡경사 주행(Cross-Slope Traversal) 중 횡방향 하중 이동(Lateral Load Transfer)은 한쪽 서스펜션 요소를 압축하고 반대쪽을 확장시킨다. 과도한 차체 롤(Body Roll)은 안정성 여유(Stability Margin)를 감소시키고 바퀴 하중을 변화시킬 수 있다. 적절한 롤 강성(Roll Stiffness)과 서스펜션 형상은 지형 적응성(Terrain Conformity)을 희생하지 않으면서 이러한 영향을 제어하는 데 도움이 된다.

탑재 하중 변화(Payload Variation)는 산업용 자율이동로봇(Industrial Autonomous Mobile Robot)에 중요한 과제를 발생시킨다. 무부하 차량(Unloaded Vehicle)에 최적화된 서스펜션은 무거운 장비나 자재를 운반할 때 과도하게 압축될 수 있다. 반대로 최대 탑재 하중(Maximum Payload)을 기준으로 선정된 스프링은 경부하 운용(Lightly Loaded Operation)에서 충분한 순응성(Compliance)을 제공하지 못할 수 있다. 점진적 강성 스프링(Progressive Spring), 조절식 초기 하중(Adjustable Preload), 제어형 서스펜션 시스템(Controlled Suspension System)은 더 넓은 운용 하중 범위(Operating Load Range)에 대응할 수 있다.

구조 내구성(Structural Durability)은 서스펜션 개발(Suspension Development) 전 과정에서 고려해야 한다. 컨트롤 암(Control Arm), 피벗(Pivot), 베어링(Bearing), 장착 브래킷(Mounting Bracket)은 수직 충격(Vertical Impact), 종방향 견인력(Longitudinal Traction Force), 횡방향 힘(Lateral Force), 비틀림 하중(Torsional Loading)의 반복적인 조합을 받는다. 험지 주행(Rough-Terrain Operation)은 다양한 진폭의 하중 주기(Variable-Amplitude Loading Cycle)를 다수 발생시키므로 피로 저항(Fatigue Resistance)이 특히 중요하다. 관절 밀봉(Joint Sealing), 윤활(Lubrication), 부식 방지(Corrosion Protection), 점검 접근성(Inspection Accessibility)도 장기 신뢰성(Long-Term Reliability)에 영향을 준다.

운동학 시뮬레이션(Kinematic Simulation)은 독립 서스펜션 형상(Independent Suspension Geometry)을 평가하기 위한 초기 방법을 제공한다. 모델은 허용 이동 범위(Allowable Travel Range) 전체에서 서스펜션 링크(Suspension Link), 관절(Joint), 바퀴 궤적(Wheel Trajectory)을 표현한다. 엔지니어는 시제품(Prototype)을 제작하기 전에 간섭(Interference), 불리한 정렬 변화(Unfavorable Alignment Variation), 기계적 이동 한계(Mechanical Travel Limitation)를 식별할 수 있다. 다물체 동역학 시뮬레이션(Multibody Dynamic Simulation)은 질량(Mass), 관성(Inertia), 스프링 특성(Spring Characteristic), 감쇠(Damping), 바퀴-지면 접촉력(Wheel-Ground Contact Force)을 포함하여 이러한 평가를 확장한다.

물리적 검증(Physical Validation)에는 대표적인 장애물(Representative Obstacle)에 대한 바퀴 이동 거리 측정(Wheel Travel Measurement), 서스펜션 힘 특성 평가(Suspension Force Characterization), 차체 가속도(Chassis Acceleration), 접지 거동(Contact Behavior)이 포함되어야 한다. 시험은 압축 한계(Compression Limit), 리바운드 한계(Rebound Limit), 비대칭 지형 입력(Asymmetric Terrain Input), 다양한 탑재 하중 조건(Payload Condition)을 검토해야 한다. 반복 측정(Repeated Measurement)은 비선형 마찰(Nonlinear Friction), 기계적 이력 현상(Mechanical Hysteresis), 예상하지 못한 바닥 충돌(Unexpected Bottoming), 예측된 서스펜션 거동(Predicted Suspension Behavior)과 실제 거동 사이의 차이를 식별하는 데 도움이 된다.

독립 바퀴 서스펜션(Independent Wheel Suspension)은 고급 이동 로봇(Advanced Mobile Robot)의 지형 적응성(Terrain Conformity), 승차 품질(Ride Quality), 바퀴-지면 상호작용(Wheel-Ground Interaction)을 개선하기 위한 유연한 접근법을 제공한다. 이러한 이점은 링크 형상(Linkage Geometry), 스프링 강성(Spring Stiffness), 감쇠(Damping), 바퀴 이동 거리(Wheel Travel), 구조적 하중 지지 능력(Structural Capacity)의 적절한 선정에 따라 결정된다. 성공적인 엔지니어링(Engineering)을 위해서는 이동 성능(Mobility Performance), 구동계 통합(Drivetrain Integration), 안정성(Stability), 내구성(Durability), 운용 지형 범위(Operating Terrain Envelope)를 종합적으로 평가해야 한다.

## 09.04 Bogie Tandem and Walking Beam Layouts

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

보기(Bogie), 탠덤(Tandem), 워킹 빔(Walking Beam) 배치 구조는 다륜 차량(Multiwheel Vehicle)의 바퀴-지면 접촉(Wheel-Ground Contact)과 하중 분포(Load Distribution)를 개선하기 위해 설계된 기계적 구성(Mechanical Arrangement)이다. 이러한 구조는 두 개 이상의 바퀴를 공통 구조 부재(Shared Structural Member)로 연결하여 지면 높이가 변화할 때 상대 운동(Relative Movement)을 허용한다. 주요 목적은 모든 바퀴에 완전한 독립 서스펜션(Independent Suspension)을 적용하지 않고도 불규칙한 지면에 적응하면서 차량 중량을 여러 접촉 지점(Contact Point)에 분산하는 것이다.

보기(Bogie)는 공통 프레임(Common Frame)이나 관절형 링크(Articulated Linkage)를 통해 여러 바퀴를 지지하는 바퀴 지지 어셈블리(Wheel-Supporting Assembly)이다. 이동 로봇(Mobile Robot)에서 2륜 보기(Two-Wheel Bogie)는 일반적으로 주 차체(Main Chassis) 또는 다른 서스펜션 부재(Suspension Member)에 연결된 피벗(Pivot)을 중심으로 회전한다. 한 바퀴가 장애물을 만나면 보기의 방향이 변화하여 다른 바퀴가 접지를 유지하도록 한다. 이러한 수동 관절 운동(Passive Articulation)은 지형 적응성(Terrain Conformity)을 향상시키고 강체 바퀴 장착(Rigid Wheel Mounting)으로 발생하는 기하학적 제약(Geometric Constraint)을 줄인다.

탠덤 배치(Tandem Layout)는 두 바퀴를 차량 진행 방향의 종방향(Longitudinal Direction)을 따라 연속적으로 배치하는 구조이다. 바퀴들은 강체 프레임(Rigid Frame), 관절형 보기(Articulated Bogie), 독립 서스펜션 요소(Independent Suspension Element)를 통해 연결될 수 있다. 따라서 탠덤 구성(Tandem Configuration)은 특정 서스펜션 기구(Suspension Mechanism)가 아니라 바퀴 배치(Wheel Arrangement)를 의미한다. 이동 특성(Mobility Characteristic)은 바퀴 간격(Wheel Spacing), 피벗 위치(Pivot Placement), 하중 분담 형상(Load-Sharing Geometry), 바퀴의 구동(Drive), 조향(Steering), 수동 회전(Passive Rolling) 여부에 따라 달라진다.

워킹 빔 서스펜션(Walking-Beam Suspension)은 중앙 장착 지점(Central Mounting Point)을 중심으로 회전하는 빔(Beam)을 사용하며, 양쪽 끝 부근에 바퀴 또는 차축 어셈블리(Axle Assembly)를 지지한다. 한 바퀴가 장애물 위로 상승하면 빔이 회전하여 다른 바퀴가 차체에 대해 상대적으로 하강하도록 한다. 이러한 움직임은 수동적인 기하학적 하중 적응(Passive Geometric Load Accommodation)을 제공한다. 워킹 빔 기구(Walking-Beam Mechanism)는 불규칙한 지면을 운행하는 저속 중량 차량(Slow-Moving Heavy Vehicle)과 로봇 플랫폼(Robotic Platform)에 폭넓게 적용할 수 있다.

보기와 워킹 빔 구조의 차이는 절대적인 구분이라기보다 주로 구조적 차이(Architectural Difference)에 있다. 워킹 빔은 2륜 보기(Two-Wheel Bogie)로 기능할 수 있으며, 보기에는 추가적인 링크(Link), 스프링(Spring), 여러 바퀴 위치(Wheel Position)가 포함될 수 있다. 탠덤은 바퀴의 종방향 배치(Longitudinal Arrangement)를 설명하며 두 구조 중 어느 방식으로도 구현할 수 있다. 따라서 엔지니어는 용어에만 의존하기보다 실제 링크 형상(Linkage Geometry)과 자유도(Degree of Freedom)를 확인해야 한다.

보기 피벗(Bogie Pivot)의 위치는 연결된 바퀴 사이의 하중 분포(Load Distribution)에 큰 영향을 미친다. 대략 대칭적인 형상(Symmetric Geometry)을 가진 중앙 피벗(Central Pivot)은 이상적인 정적 조건(Ideal Static Condition)에서 균형 잡힌 반력(Balanced Reaction)을 형성하는 데 유리할 수 있다. 피벗을 한쪽 바퀴 방향으로 이동시키면 기계적 지레 효과(Mechanical Leverage)가 변화하여 의도적으로 지지 하중(Supported Load)을 편중시킬 수 있다. 그러나 실제 바퀴 반력(Wheel Reaction)은 지형 접촉 형상(Terrain Contact Geometry), 외력(External Force), 관절 마찰(Joint Friction), 차량 무게중심(Center of Gravity)의 위치에도 영향을 받는다.

워킹 빔 형상(Walking-Beam Geometry)은 수직 바퀴 변위(Vertical Wheel Displacement)와 빔 회전(Beam Rotation) 사이의 관계를 결정한다. 대칭형 빔(Symmetric Beam)에서는 기하학적 구속 조건(Geometric Constraint)에 따라 한 바퀴의 상승 운동이 빔 피벗을 기준으로 반대쪽 바퀴의 하강 운동을 동반한다. 이러한 움직임은 차체에 전달되는 수직 교란(Vertical Disturbance)을 줄일 수 있다. 그러나 관절 각도(Articulation Angle)가 커지거나 바퀴 접촉 조건(Wheel Contact Condition)이 변화하면 이러한 관계는 비선형적(Nonlinear)으로 변한다.

탠덤 보기 배치(Tandem Bogie Layout)의 주요 장점 중 하나는 국부적인 지면 함몰부(Localized Terrain Depression)를 가로질러 지지할 수 있는 능력이다. 선행 바퀴(Leading Wheel)가 얕은 바퀴 자국 홈(Rut)이나 포트홀(Pothole)에 진입할 때 후행 바퀴(Trailing Wheel)는 더 높은 지면에 남아 어셈블리를 계속 지지할 수 있다. 반대로 선행 바퀴가 장애물을 오를 때 후행 바퀴는 추가적인 지지를 제공할 수 있다. 이러한 거동의 효과는 바퀴 간격과 장애물 치수(Obstacle Dimension)의 관계 및 사용 가능한 관절 운동 거리(Articulation Travel)에 따라 결정된다.

장애물 등반(Obstacle Climbing)은 각 바퀴가 지형 장애물(Terrain Feature)에 접촉하면서 발생하는 접촉력(Contact Force)의 순차적인 변화를 수반한다. 선행 바퀴는 초기에 증가된 저항(Increased Resistance)을 경험하며 추가적인 구동 토크(Driving Torque)가 필요할 수 있다. 보기가 회전하면 하중 분포가 변화하고 후행 바퀴가 지지력(Support Force) 또는 추진력(Propulsion)에 기여한다. 선행 바퀴가 장애물 상단에 도달하면 두 번째 바퀴는 서로 다른 기계적 구성(Mechanical Configuration)에서 접근하게 되며, 이에 따라 자체적인 등반 요구 조건(Climbing Requirement)이 달라진다.

보기가 접지를 유지할 수 있다고 해서 바퀴 하중(Wheel Loading)이 균등하게 분배되는 것은 아니다. 불규칙한 지형(Irregular Terrain)에서는 한 바퀴가 어셈블리 하중(Assembly Load)의 대부분을 지지하는 반면 다른 바퀴에는 제한적인 수직 하중(Normal Force)만 작용할 수 있다. 관절 형상(Joint Geometry)과 접촉 반력(Contact Reaction)이 순간적인 하중 분포(Instantaneous Load Distribution)를 결정한다. 구동형 탠덤 바퀴(Driven Tandem Wheel)에서는 유효 견인력(Useful Traction)이 단순한 물리적 접촉이 아니라 사용 가능한 수직 하중과 노면 마찰(Surface Friction)에 의해 결정되므로 이러한 구분이 특히 중요하다.

수동 워킹 빔 시스템(Passive Walking-Beam System)은 일반적으로 전용 관절 구동기(Articulation Actuator) 없이 작동한다. 각도 위치(Angular Position)는 중력(Gravity), 지면 반력(Ground Reaction), 기계적 구속 조건(Mechanical Constraint), 관절 저항(Joint Resistance)에 의해 결정된다. 이는 제어 복잡성(Control Complexity)을 줄이고 기계적 신뢰성(Mechanical Reliability)을 향상시킬 수 있다. 그러나 수동 작동(Passive Operation)은 바퀴 하중이나 서스펜션 자세(Suspension Posture)를 직접 지정하는 능력을 제한하므로 기구의 거동은 지형 형상과 지지 질량 분포(Supported Mass Distribution)에 민감해진다.

스프링 보조 보기(Spring-Assisted Bogie)는 빔, 차체 또는 바퀴 지지 링크(Wheel-Supporting Link) 사이에 탄성 요소(Elastic Element)를 추가한다. 이러한 구성 요소는 하중 분담(Load Sharing)을 변화시키고 충격 전달(Impact Transmission)을 줄이며 관절 운동 이후 복원력(Restoring Force)을 제공할 수 있다. 진동(Oscillation)과 과도 운동(Transient Movement)을 제어하기 위해 댐퍼(Damper)를 추가할 수도 있다. 이러한 구조는 수동 기하학적 적응(Passive Geometric Adaptation)과 탄성 서스펜션 거동(Compliant Suspension Behavior)을 결합하지만, 기계적 복잡성이 증가하고 추가적인 조정(Tuning)이 필요하다.

탠덤 보기(Tandem Bogie)의 설계에서는 축간거리(Wheelbase)와 연속된 접촉 지점(Contact Point) 사이의 간격을 고려해야 한다. 짧은 간격(Short Spacing)은 소형화(Compactness)에 유리하고 구조적 굽힘 모멘트(Structural Bending Moment)를 줄일 수 있지만 넓은 간극(Wide Gap)을 가로지르는 능력을 제한할 수 있다. 긴 간격(Long Spacing)은 특정 함몰 지형(Depression)에 대한 지지 능력을 향상시킬 수 있지만 회전 저항(Turning Resistance), 차체 배치 요구 조건(Chassis Packaging Requirement), 장애물 간섭 가능성을 증가시킨다. 최적 간격(Optimal Spacing)은 목표 지형 형상(Intended Terrain Profile)에 따라 결정된다.

지상고(Ground Clearance)는 보기 프레임(Bogie Frame)의 형상과 관절 운동 범위(Articulation Envelope)에 영향을 받는다. 바퀴가 장애물을 성공적으로 올라가더라도 낮게 장착된 빔(Low-Mounted Beam)이나 중앙 피벗(Central Pivot)이 지면과 접촉하면 추가적인 전진이 불가능해질 수 있다. 설계자는 평탄한 지면(Level Ground)에서뿐 아니라 여러 관절 각도(Articulation Angle)에서 간극(Clearance)을 평가해야 한다. 여러 바퀴가 관절형 지지 구조(Articulated Support Structure)를 공유하더라도 접근각(Approach Angle), 이탈각(Departure Angle), 브레이크오버 조건(Breakover Condition)은 여전히 중요하다.

다륜 차량(Multiwheel Vehicle)은 여러 보기 어셈블리(Bogie Assembly)를 적용하여 6개, 8개 또는 그 이상의 바퀴에 하중을 분산할 수 있다. 각 어셈블리는 추가적인 수동 운동(Passive Motion)을 제공하여 국부적인 지형 변화(Local Terrain Variation)에 적응하도록 한다. 그러나 관절형 그룹(Articulated Group)의 수가 증가하면 구조 연결부(Structural Interface), 베어링(Bearing), 잠재적인 간섭 조건(Interference Condition)도 증가한다. 따라서 전체 구조는 접지 연속성(Contact Continuity), 하중 분포, 제조 복잡성(Manufacturing Complexity), 정비 용이성(Serviceability) 사이의 균형을 확보해야 한다.

6륜 차량(Six-Wheel Vehicle)에서는 보기가 두 바퀴를 지지하고 별도의 로커(Rocker) 또는 차체 부재(Chassis Member)가 세 번째 바퀴를 지지할 수 있다. 이러한 배치는 대규모 관절 운동(Large-Scale Articulation)과 국부적인 바퀴 쌍 적응(Local Wheel-Pair Adaptation)을 결합할 수 있다. 8륜 차량(Eight-Wheel Vehicle)에서는 양쪽에 각각 두 개의 탠덤 보기(Tandem Bogie)를 설치하거나 관절형 차체 구간(Articulated Chassis Section)에 분산 배치할 수 있다. 이러한 구성은 여러 지지 지점(Support Point)을 제공하지만 하중 이동(Load Transfer)과 회전 거동(Turning Behavior)을 신중하게 평가해야 한다.

스키드 조향(Skid Steering)은 종방향으로 분리된 여러 바퀴가 회전 중 횡방향 운동(Lateral Motion)에 저항하기 때문에 탠덤 및 워킹 빔 배치에 추가적인 과제를 발생시킨다. 필요한 회전 토크(Turning Torque)는 바퀴 간격(Wheel Spacing), 윤거(Track Width), 타이어 특성(Tire Property), 지면 마찰(Terrain Friction), 개별 수직 하중(Individual Normal Load)에 따라 결정된다. 보기 관절 운동(Bogie Articulation)은 기동 중 이러한 하중을 변화시켜 조향 저항(Steering Resistance)이 구성 상태에 따라 달라지도록 한다. 마찰이 높은 노면(High-Friction Surface)에서는 상당한 타이어 스크럽(Tire Scrub)과 관절 하중(Joint Loading)이 발생할 수 있다.

구동형 탠덤 바퀴(Driven Tandem Wheel)는 적절한 동력 전달 구조(Power Transmission Arrangement)가 필요하다. 독립 허브 모터(Independent Hub Motor)는 기계적 동력 전달 경로(Mechanical Routing)를 단순화하지만 바퀴와 함께 움직이는 질량(Wheel-Associated Mass)을 증가시키고 전기 구성 요소(Electrical Component)를 지형 충격(Terrain Impact)에 노출시킨다. 중앙 집중형 모터(Centralized Motor)는 빔 회전을 수용할 수 있는 축(Shaft), 체인(Chain), 기어(Gear) 또는 기타 동력 전달 장치(Transmission)를 사용할 수 있다. 기계 설계는 전체 관절 운동 범위에서 변화하는 정렬(Alignment), 관절 운동(Joint Movement), 밀봉 요구 조건(Sealing Requirement), 토크 반력(Torque Reaction)을 고려해야 한다.

워킹 빔 시스템(Walking-Beam System)의 구조 하중(Structural Loading)은 중앙 피벗(Central Pivot), 빔 부재(Beam Member), 바퀴 장착 연결부(Wheel Mounting Interface)에 집중된다. 이러한 구성 요소는 수직 반력(Vertical Reaction), 종방향 구동력(Longitudinal Driving Force), 횡방향 하중(Lateral Load), 충격 모멘트(Impact Moment)가 결합된 하중을 받는다. 반복적인 지형 전이(Terrain Transition)는 주기적 응력(Cyclic Stress)을 발생시키므로 피로 성능(Fatigue Performance)이 특히 중요하다. 베어링 하중 용량(Bearing Capacity), 축 강성(Shaft Stiffness), 용접 품질(Weld Quality), 부식 방지(Corrosion Protection)는 예상 운용 환경(Operating Environment)에 맞춰 평가해야 한다.

변형 가능한 지형(Deformable Terrain)에서 보기 어셈블리(Bogie Assembly)의 거동은 단단한 장애물(Rigid Obstacle)에서의 성능과 다르다. 바퀴 침하(Wheel Sinkage)는 유효 접촉 형상(Effective Contact Geometry)을 변화시키고 탠덤 바퀴 사이에 불균등한 저항(Unequal Resistance)을 발생시킬 수 있다. 후행 바퀴(Trailing Wheel)는 선행 바퀴(Leading Wheel)에 의해 이미 다져지거나 교란된 토양(Compacted or Disturbed Soil)을 통과할 수 있다. 따라서 하중 분담(Load Sharing)과 견인력(Traction)은 토양 강도(Soil Strength), 바퀴 치수(Wheel Dimension), 슬립(Slip), 연속된 바퀴 자국(Successive Wheel Track) 사이의 상호작용에 따라 달라진다.

운동학 해석(Kinematic Analysis)은 보기와 워킹 빔 형상(Bogie and Walking-Beam Geometry)을 비교하기 위한 기초를 제공한다. 링크 길이(Link Length), 피벗 좌표(Pivot Coordinate), 바퀴 반경(Wheel Radius), 관절 운동 한계(Articulation Limit)는 실현 가능한 구성(Feasible Configuration)의 범위를 정의한다. 정적 평형 해석(Static Equilibrium Analysis)은 선택된 지형 조건(Terrain Condition)에서 바퀴 반력(Wheel Reaction)과 관절 하중(Joint Load)을 추정한다. 동역학 시뮬레이션(Dynamic Simulation)은 이러한 모델을 확장하여 충격(Impact), 진동(Oscillation), 일시적인 바퀴 하중 감소(Transient Wheel Unloading), 차량 속도(Vehicle Speed)의 영향을 분석한다.

물리적 검증(Physical Validation)에는 통제된 단차 등반(Controlled Step Climbing), 포트홀 통과(Pothole Crossing), 비대칭 장애물(Asymmetric Obstacle), 반복적인 험지 주행(Repeated Rough-Terrain Traversal)이 포함되어야 한다. 빔 각도(Beam Angle), 바퀴 수직 하중(Wheel Normal Force), 모터 토크(Motor Torque), 차체 가속도(Chassis Acceleration), 구조 변형률(Structural Strain)을 측정하면 실제 성능을 특성화할 수 있다. 동일한 기구라도 하중 분포와 지형 특성이 변화하면 서로 다른 거동을 보일 수 있으므로 시험에는 다양한 탑재 하중(Payload)과 노면 조건(Surface Condition)을 포함해야 한다.

보기(Bogie), 탠덤(Tandem), 워킹 빔(Walking Beam) 배치 구조는 다륜 로봇 차량(Multiwheel Robotic Vehicle)에서 완전 독립 서스펜션(Fully Independent Suspension)을 대체할 수 있는 실용적인 대안을 제공한다. 주요 장점은 비교적 단순한 기계적 연동(Mechanical Coordination)으로 불규칙한 지형에서 유효한 지지(Useful Support)를 유지할 수 있는 수동 기하학적 적응(Passive Geometric Adaptation)에 있다. 성공적인 구조 선정(Architecture Selection)을 위해서는 관절 형상(Articulation Geometry), 바퀴 간격(Wheel Spacing), 하중 분담(Load Sharing), 견인력(Traction), 구조 내구성(Structural Durability), 조향 저항(Steering Resistance), 실험적으로 검증된 통과 한계(Experimentally Verified Traversal Limit)를 통합적으로 평가해야 한다.

## 09.05 Multiwheel Ground Contact Continuity

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

다륜 차량의 지면 접촉 연속성(Multiwheel Ground Contact Continuity)은 지형의 높이, 노면 불규칙성(Surface Irregularity), 국부적인 장애물이 변화하는 상황에서도 차량이 유효한 바퀴-지면 접촉(Wheel-Ground Contact)을 유지하는 능력을 의미한다. 다륜 플랫폼(Multiwheel Platform)에서 이러한 능력은 바퀴 배치(Wheel Arrangement), 서스펜션 형상(Suspension Geometry), 차체 관절 구조(Chassis Articulation), 하중 분포(Load Distribution)에 따라 결정된다. 여러 바퀴에 걸쳐 접촉을 유지하면 변화하는 지형 조건에서도 차량의 지지 능력과 추진 능력을 보존하는 데 도움이 된다.

지면 접촉 연속성(Ground Contact Continuity)은 특히 6륜, 8륜 및 기타 다축 로봇 플랫폼(Multi-Axle Robotic Platform)에서 중요하다. 기존 4륜 차량과 달리 이러한 구조는 더 많은 접촉 지점(Contact Point)에 차량 질량을 분산한다. 그러나 바퀴 수를 증가시키는 것만으로 더 나은 접촉 상태가 보장되지는 않는다. 적절한 서스펜션 관절 운동(Suspension Articulation)과 구조적 순응성(Structural Compliance)이 없으면 불규칙한 지형에서 여러 바퀴의 하중이 동시에 부분적으로 감소하거나 접촉을 상실할 수 있다.

기본적인 기계적 요구사항(Fundamental Mechanical Requirement)은 과도한 차체 수직 변위(Vertical Displacement)나 비틀림(Chassis Twisting)을 발생시키지 않으면서 지형 높이 차이를 수용하는 것이다. 개별 바퀴가 장애물에 접촉하면 서스펜션 링크(Suspension Link)와 관절형 구조(Articulated Structure)는 충분한 지지력을 유지하면서 상대적인 움직임을 허용해야 한다. 이러한 기구의 효과는 사용 가능한 바퀴 이동 거리(Wheel Travel), 관절 형상(Joint Geometry), 차체 강성(Chassis Stiffness), 인접 바퀴 사이의 공간적 관계(Spatial Relationship)에 따라 결정된다.

바퀴 접촉 연속성(Wheel Contact Continuity)은 균등한 바퀴 하중(Equal Wheel Loading)과 구분해야 한다. 차량은 모든 바퀴가 물리적으로 접촉하는 상태를 유지하면서도 개별 접촉면(Contact Patch)에 상당히 다른 수직 하중(Normal Force)이 작용할 수 있다. 일부 바퀴는 차량 중량의 대부분을 지지하는 반면 다른 바퀴는 상대적으로 적은 지지력만 제공할 수 있다. 따라서 공학적 평가는 단순한 접촉 여부뿐 아니라 각 바퀴에서 확보할 수 있는 수직 하중의 크기도 고려해야 한다.

수직 하중(Normal Force)은 개별 바퀴의 견인 능력(Traction Capability)을 결정하는 주요 요소이다. 타이어가 생성할 수 있는 최대 종방향 힘(Longitudinal Force)은 수직 하중과 지면의 마찰 특성(Friction Characteristic)에 따라 달라진다. 바퀴의 하중이 감소하면 타이어가 지면과 접촉하고 있더라도 사용 가능한 추진력(Available Propulsion Force)은 감소한다. 따라서 유효한 접촉을 유지하려면 단순히 접촉하는 바퀴의 수를 최대화하는 것이 아니라 적절한 하중 분포를 확보해야 한다.

서스펜션 관절 운동(Suspension Articulation)은 접촉 연속성을 유지하기 위한 주요 기계적 수단 중 하나이다. 독립 서스펜션(Independent Suspension)은 개별 바퀴가 차체에 대해 움직이도록 하며, 로커-보기 구조(Rocker-Bogie)와 워킹 빔 구조(Walking Beam)는 기계적 링크를 통해 여러 바퀴의 움직임을 조정한다. 각 구조는 지형 높이 변화에 대응하는 서로 다른 방식을 제공한다. 그 효과는 관절 운동 범위(Articulation Range), 기계적 구속 조건(Mechanical Constraint), 지지 구조를 통해 전달되는 힘의 분포에 따라 달라진다.

강체 다륜 차체(Rigid Multiwheel Chassis) 구성에서는 바퀴 위치가 구조적 형상(Structural Geometry)에 의해 강하게 제한된다. 한 바퀴가 높은 장애물에 접촉하면 차체가 해당 변위를 인접 바퀴로 전달할 수 있다. 이로 인해 반대편 또는 인접 바퀴가 지면 접촉을 상실할 수 있다. 이러한 조건은 유효 지지 면적(Effective Support Area)을 감소시키고 남아 있는 접촉 지점에 국부적인 과부하(Localized Overload)를 발생시킬 수 있다.

관절형 차체 구조(Articulated Chassis Structure)는 지지 구간 사이의 상대 운동을 허용하여 이러한 기하학적 제약을 일부 완화한다. 중앙 피벗(Central Pivot), 로커 링크(Rocker Linkage), 보기 기구(Bogie Mechanism)는 전체 차량 본체가 동일한 움직임을 따르지 않고도 바퀴 높이 차이를 수용할 수 있도록 한다. 이는 다륜 플랫폼이 불규칙한 지면에서 접촉을 유지하는 능력을 향상시키지만, 관절 운동 한계(Articulation Limit)와 구조적 간섭(Structural Interference)은 여전히 고려해야 한다.

축간거리(Wheelbase)와 바퀴 간격(Wheel Spacing)은 접촉 연속성에 큰 영향을 미친다. 바퀴 간격이 짧으면 짧은 지형 변화 구간에서 빈번한 지지 지점을 제공할 수 있지만, 여러 바퀴가 동일한 장애물에 동시에 접촉할 가능성이 있다. 간격이 넓으면 특정 함몰부를 가로지르는 능력이 향상되고 더 넓은 지형 요소에 걸쳐 지지력을 분산할 수 있다. 그러나 지나치게 넓은 간격은 차체 크기(Chassis Dimension), 회전 저항(Turning Resistance), 서로 가까이 배치된 장애물에서 접촉을 상실할 가능성을 증가시킬 수 있다.

바퀴 직경(Wheel Diameter)과 지형 형상(Terrain Geometry)의 관계도 접촉 연속성에 영향을 미친다. 큰 바퀴는 일부 노면 불규칙성을 상대적으로 작은 수직 변위로 통과할 수 있으며, 심각한 바퀴 하중 감소(Wheel Unloading)의 가능성을 줄일 수 있다. 작은 바퀴는 반경에 비해 지형 요소의 영향을 더 크게 받으므로 더 큰 서스펜션 이동 거리(Suspension Travel)나 정교한 관절 구조가 필요할 수 있다. 따라서 바퀴 직경은 바퀴 간격 및 서스펜션 구성과 함께 평가해야 한다.

차량이 계단, 함몰부, 암석, 불규칙한 지면을 통과하면 다륜 접촉 조건(Multiwheel Contact Condition)은 지속적으로 변화한다. 선행 바퀴(Leading Wheel)가 장애물을 오를 때 링크 형상(Linkage Geometry)과 차량 구성에 따라 해당 바퀴의 수직 하중이 증가하거나 감소할 수 있다. 이에 따른 하중 재분배(Load Redistribution)는 중간 바퀴와 후륜에 영향을 미친다. 성공적인 설계는 최초 접촉 상황만 평가하는 것이 아니라 전체 장애물 통과 과정에서 충분한 지지력과 견인력을 유지해야 한다.

차축 간 비대칭 지형 조건(Cross-Axle Terrain Condition)은 차량 양쪽 바퀴가 서로 다른 높이에 접촉할 수 있으므로 특히 까다롭다. 한쪽은 상승하고 다른 쪽은 낮은 지면에 남아 차체 롤(Chassis Roll)과 횡방향 하중 이동(Lateral Load Transfer)을 발생시킬 수 있다. 충분한 관절 운동이 없으면 일부 바퀴의 하중이 감소하거나 구조물에 과도한 하중이 작용할 수 있다. 적절한 서스펜션 형상은 허용 가능한 안정성 여유(Stability Margin)를 유지하면서 이러한 높이 차이를 수용하도록 돕는다.

차체 비틀림 강성(Chassis Torsional Stiffness)도 다륜 지면 접촉에 영향을 미친다. 구조 강성이 지나치게 높으면 바퀴 어셈블리가 불규칙한 지면에 독립적으로 적응하는 것을 방해할 수 있으며, 반대로 강성이 부족하면 원하지 않는 변형과 정렬 오차(Alignment Error)가 발생할 수 있다. 설계에서는 구조적 건전성(Structural Integrity)과 제어된 순응성(Controlled Compliance) 사이의 균형을 확보해야 한다. 일부 플랫폼에서는 관절형 서스펜션 링크가 필요한 지형 적응성을 제공하는 동안 중앙 차체는 탑재 장비와 민감한 장치를 보호할 수 있도록 충분한 강성을 유지한다.

지면 접촉 연속성은 차량 무게중심(Center of Gravity) 위치와 탑재 하중 분포(Payload Distribution)의 영향도 받는다. 무게중심이 높거나 크게 편향되어 있으면 지형 통과 중 수직 하중 분포가 변화한다. 차량이 장애물을 오르거나 횡경사면을 통과할 때 하중 이동(Load Transfer)은 특정 바퀴의 수직 하중을 감소시킬 수 있다. 차체 중심에서 멀리 장착된 무거운 탑재 하중은 이러한 변화를 더욱 증가시킬 수 있다. 따라서 탑재 하중 배치(Payload Placement)는 서스펜션과 바퀴 배치 설계의 일부로 고려해야 한다.

변형 가능한 지형(Deformable Terrain)에서는 바퀴 하중에 의해 지면 자체가 변화하기 때문에 접촉 유지가 더욱 복잡해진다. 모래(Sand), 진흙(Mud), 약한 토양(Weak Soil)은 개별 바퀴 아래에서 변형되어 서로 다른 침하 깊이(Sinkage Depth)와 접촉 형상(Contact Geometry)을 발생시킬 수 있다. 바퀴가 지면에 물리적으로 박혀 있더라도 충분한 견인력을 생성하지 못할 수 있다. 이러한 접촉 거동은 토양 강도(Soil Strength), 바퀴 치수(Wheel Dimension), 접촉 압력(Contact Pressure), 지면의 전단 특성(Shear Characteristic)에 따라 결정된다.

구동형 다륜 차량(Driven Multiwheel Vehicle)에서는 접촉 연속성을 토크 분배(Torque Distribution)와 연계해야 한다. 모든 바퀴에 동일한 토크를 적용하면 하중이 적은 바퀴는 공회전(Wheel Spin)하는 반면, 하중이 큰 바퀴는 추가적인 견인력을 생성할 수 있는 상태로 남을 수 있다. 적절한 구동계 제어 전략(Drivetrain Control Strategy)은 바퀴 속도(Wheel Speed), 추정 수직 하중(Estimated Normal Load), 슬립 비율(Slip Ratio), 지형 조건(Terrain Condition)을 고려해야 한다. 이러한 접근법은 사용 가능한 접촉력(Contact Force)의 활용도를 높이고 불필요한 에너지 소비를 줄인다.

바퀴 슬립(Wheel Slip)은 바퀴-지면 상호작용(Wheel-Ground Interaction)의 성능 저하를 나타내는 중요한 지표이다. 과도한 종방향 슬립(Longitudinal Slip)은 일반적으로 바퀴가 차량의 실제 전진 속도에 비해 더 빠르게 회전하고 있음을 의미하며, 이는 적용된 구동 토크에 비해 사용 가능한 견인력이 부족하기 때문에 발생하는 경우가 많다. 그러나 관절 운동 중에는 바퀴마다 서로 다른 궤적을 따를 수 있으므로 바퀴 속도 차이가 항상 접촉 상실을 의미하지는 않는다. 따라서 슬립 추정(Slip Estimation)은 차량 운동(Vehicle Motion), 바퀴 형상(Wheel Geometry), 서스펜션 구성(Suspension Configuration)을 함께 고려해야 한다.

회전 거동(Turning Behavior)은 다륜 차량에서 추가적인 접촉 변화를 발생시킨다. 차동 조향(Differential Steering)이나 스키드 조향(Skid Steering) 중에는 여러 바퀴 접촉면에 횡방향 힘(Lateral Force)이 작용하며 차체 전체의 수직 하중을 재분배할 수 있다. 특히 차량이 마찰이 높은 노면에서 운행하면 종방향 위치가 다른 바퀴들이 서로 다른 회전 조건을 경험한다. 서스펜션 관절 운동은 이러한 하중을 변화시키고 회전 저항(Turning Resistance)과 차량 안정성(Vehicle Stability)에 영향을 미칠 수 있다.

지면 접촉 연속성은 동적 운용 조건(Dynamic Operating Condition)에서도 평가해야 한다. 높은 속도에서는 바퀴 어셈블리가 급격한 지형 불규칙성을 통과할 때 일시적인 하중 감소(Transient Unloading)를 경험할 수 있다. 서스펜션 감쇠(Suspension Damping), 비현가 질량(Unsprung Mass), 타이어 순응성(Tire Compliance), 차체 관성(Chassis Inertia)은 접촉력이 얼마나 빠르게 회복되는지를 결정한다. 저속 준정적 주행(Quasi-Static Traversal)에서 양호한 접촉 상태를 유지하는 구조라도 더 빠른 운행에서는 상당한 바퀴 하중 감소가 발생할 수 있다.

공학적 해석(Engineering Analysis)은 기하학적 모델링(Geometric Modeling), 정적 평형 계산(Static Equilibrium Calculation), 동역학 시뮬레이션(Dynamic Simulation)을 결합해야 한다. 기하학적 모델은 관절 운동 범위 전체에서 바퀴 궤적(Wheel Trajectory)과 접촉 상실 가능성을 식별한다. 정적 해석은 선택된 지형 구성(Terrain Configuration)에서 수직 하중 분포를 추정하며, 동적 모델은 일시적인 접촉 변화와 충격 응답(Impact Response)을 분석한다. 이러한 방법은 유효한 접촉을 유지하는 데 필요한 기계적 조건에 대해 상호 보완적인 정보를 제공한다.

물리적 검증(Physical Validation)에는 대표적인 지형 프로파일(Representative Terrain Profile)과 반복 가능한 시험 절차(Repeatable Testing Procedure)가 필요하다. 시험에는 비대칭 장애물(Asymmetric Obstacle), 차축 간 높이 차이(Cross-Axle Elevation Difference), 함몰부(Depression), 암석(Rock), 변형 가능한 지면(Deformable Surface)을 포함해야 한다. 개별 바퀴 하중(Individual Wheel Load), 서스펜션 변위(Suspension Displacement), 바퀴 속도(Wheel Speed), 모터 토크(Motor Torque), 슬립 비율(Slip Ratio), 차체 자세(Chassis Attitude)를 측정하면 접촉 성능 저하(Contact Degradation)를 식별하는 데 도움이 된다. 차량 질량 분포가 접촉 연속성에 상당한 영향을 미치므로 다양한 탑재 하중 조건(Payload Condition)에서 시험해야 한다.

유용한 공학적 성능 지표(Engineering Performance Measure) 중 하나는 정의된 통과 조건(Traversal Condition)에서 바퀴 전체에 걸쳐 유지되는 최소 수직 하중(Minimum Normal Load)이다. 그 밖의 관련 지표에는 유효 접촉을 유지하는 바퀴의 비율(Percentage of Wheels Maintaining Effective Contact), 바퀴 하중 감소 지속 시간(Duration of Wheel Unloading), 견인력 활용률(Traction Utilization), 인접 바퀴 사이의 수직 하중 변화량(Variation in Normal Force)이 포함된다. 이러한 측정값을 이용하면 동일한 지형 및 탑재 하중 조건에서 서로 다른 서스펜션과 다륜 구조를 비교할 수 있다.

다륜 지면 접촉 연속성(Multiwheel Ground Contact Continuity)은 궁극적으로 바퀴 형상(Wheel Geometry), 서스펜션 관절 운동(Suspension Articulation), 차체 구조(Chassis Structure), 하중 분포(Load Distribution), 구동계 거동(Drivetrain Behavior), 지형 역학(Terrain Mechanics)의 상호작용에 의해 결정되는 시스템 수준의 특성(System-Level Property)이다. 단순히 바퀴 수를 증가시키는 것만으로 이동 성능(Mobility)이 향상되는 것은 아니다. 성공적인 공학 설계(Engineering Design)를 위해서는 안정성(Stability), 구조 내구성(Structural Durability), 조향 성능(Steering Performance), 기계적 복잡성(Mechanical Complexity) 사이의 균형을 유지하면서 전체 운용 범위(Operating Envelope)에서 충분한 수직 하중과 유효 견인력을 확보해야 한다.

## 09.06 Wheel Load Redistribution on Uneven Terrain

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

불규칙한 지형에서의 바퀴 하중 재분배(Wheel Load Redistribution on Uneven Terrain)는 다륜 차량(Multiwheel Vehicle)이 서로 다른 높이, 경사, 기하학적 불규칙성을 가진 지면을 주행할 때 개별 바퀴에 작용하는 수직력(Normal Force)이 지속적으로 변화하는 현상을 의미한다. 이러한 변화는 서스펜션 관절 운동(Suspension Articulation), 차체 운동(Chassis Movement), 차량 질량 분포(Vehicle Mass Distribution), 바퀴-지면 상호작용(Wheel-Ground Interaction)에 의해 발생한다. 이러한 거동을 이해하는 것은 까다로운 지형에서 견인력(Traction), 안정성(Stability), 구조적 건전성(Structural Integrity), 효율적인 이동 성능(Mobility)을 유지하는 데 필수적이다.

평탄한 지면(Level Ground)에서 바퀴 하중(Wheel Load)은 주로 차량 질량(Vehicle Mass), 무게중심 위치(Center-of-Gravity Position), 축간거리(Wheelbase), 윤거(Track Width), 서스펜션 특성(Suspension Characteristic)에 의해 결정된다. 이상적인 정적 조건(Ideal Static Condition)에서는 모든 바퀴에 작용하는 수직 반력(Vertical Reaction)의 합이 차량 중량(Vehicle Weight)과 평형을 이룬다. 그러나 탑재 하중 분포(Payload Distribution), 서스펜션 초기 하중(Preload), 구조적 공차(Structural Tolerance), 구동계 구성 요소(Drivetrain Component)가 개별 접촉 지점의 수직력에 차이를 발생시킬 수 있으므로 평탄한 지면에서도 바퀴 하중이 균등하다고 가정해서는 안 된다.

차량이 불규칙한 지형(Uneven Terrain)에 진입하면 바퀴 접촉 지점 사이의 높이 차이로 인해 서스펜션 변위(Suspension Displacement)와 차체 방향(Chassis Orientation)이 변화한다. 장애물을 오르는 바퀴는 접촉 형상(Contact Geometry)과 기계적 구성(Mechanical Configuration)에 따라 수직 하중이 증가하거나 감소할 수 있다. 인접 바퀴는 서스펜션 구조를 통해 이러한 변화에 반응하며, 차량 중량은 나머지 접촉 지점으로 재분배된다. 이러한 과정은 연속된 바퀴들이 서로 다른 지면 높이를 만나는 동안 지속적으로 발생한다.

무게중심(Center of Gravity)은 바퀴 하중 분포를 결정하는 근본적인 요소이다. 무게중심의 수평 및 수직 위치는 정적 및 동적 운행 중 개별 바퀴에 작용하는 수직력의 크기에 영향을 미친다. 종방향으로 편향된 무게중심은 특정 차축이나 바퀴 그룹에 하중을 증가시키며, 횡방향으로 편향된 무게중심은 차량 좌우 측면 사이에 비대칭 하중을 발생시킨다. 이러한 영향은 차량이 불규칙한 지형에서 운행할 때 더욱 커진다.

종방향 하중 이동(Longitudinal Load Transfer)은 차량이 경사로를 오르거나 내려갈 때, 가속하거나 감속할 때 발생한다. 오르막 등반(Uphill Climbing) 중에는 일반적으로 수직 하중 분포가 후륜 방향으로 이동하며, 내리막 주행(Downhill Movement)에서는 전륜의 하중이 증가하는 경향이 있다. 가속과 제동은 추가적인 동적 하중 이동(Dynamic Load Transfer)을 발생시킨다. 이러한 변화의 크기는 차량 질량, 무게중심 높이, 축간거리, 경사각(Slope Angle), 종방향 가속도(Longitudinal Acceleration)에 따라 결정된다.

횡방향 하중 이동(Lateral Load Transfer)은 차량이 횡경사면(Cross-Slope)을 주행하거나 선회 기동(Turning Maneuver)을 수행할 때 발생한다. 일반적으로 경사면 아래쪽 바퀴(Downhill Wheel)는 수직 하중이 증가하고, 위쪽 바퀴(Uphill Wheel)는 상대적으로 하중이 감소한다. 이러한 재분배는 사용 가능한 횡방향 및 종방향 견인력에 영향을 미치며 전복 안정성(Rollover Stability)을 감소시킬 수 있다. 윤거가 좁거나 무게중심이 높은 차량은 경사와 선회 조건이 결합될 때 횡방향 하중 이동에 특히 민감하다.

서스펜션 구조(Suspension Architecture)는 개별 바퀴가 유효한 수직 하중을 유지하면서 불규칙한 지형에 얼마나 효과적으로 적응하는지를 결정한다. 독립 서스펜션(Independent Suspension)은 각 바퀴가 개별적으로 높이 변화에 대응하도록 하며, 로커-보기(Rocker-Bogie)와 워킹 빔(Walking Beam) 구조는 연결된 바퀴 어셈블리를 통해 하중을 재분배한다. 강체 차축 구조(Rigid Axle Structure)는 바퀴 사이에 더 강한 기하학적 연동을 발생시킨다. 각 구조는 서로 다른 하중 이동 특성을 가지므로 목표 지형과 차량 구성에 따라 평가해야 한다.

독립 서스펜션 시스템(Independent Suspension System)에서는 스프링 강성(Spring Stiffness)과 초기 하중(Preload)이 각 바퀴에서 발생하는 수직력을 결정하는 데 영향을 미친다. 스프링 특성이 서로 다르면 차량이 평탄한 지면에 위치하더라도 정적 하중이 균등하지 않을 수 있다. 지형을 통과하는 동안 개별 서스펜션의 압축(Compression)과 리바운드(Rebound)는 차체와 바퀴 어셈블리 사이에 전달되는 힘을 변화시킨다. 따라서 예상되는 탑재 하중과 지형 조건에서 유효한 접촉 하중(Contact Load)을 유지할 수 있도록 적절한 스프링을 선정해야 한다.

관절형 다륜 시스템(Articulated Multiwheel System)은 바퀴 위치와 하중 분포 사이에 추가적인 기계적 관계를 형성한다. 로커-보기 구조(Rocker-Bogie Arrangement)에서는 로커와 보기 링크(Rocker and Bogie Link)가 바퀴 그룹 사이의 상대 운동을 허용하여 지형 높이 차이에 적응하도록 한다. 이때 발생하는 바퀴 하중은 피벗 위치(Pivot Position), 링크 길이(Link Length), 차체 질량 분포, 접촉 형상에 따라 결정된다. 관절 운동은 접촉 연속성(Contact Continuity)을 향상시킬 수 있지만 모든 바퀴에 균등한 하중이나 최대 견인력을 자동으로 보장하지는 않는다.

바퀴 하중 재분배(Wheel Load Redistribution)는 구동 바퀴(Driven Wheel)의 견인 능력에 직접적인 영향을 미친다. 사용 가능한 종방향 힘(Longitudinal Force)은 수직 하중과 접촉면의 마찰 특성(Friction Characteristic)에 의해 제한된다. 바퀴의 하중이 크게 감소하면 모터가 충분한 토크를 제공할 수 있더라도 추진력을 발생시키는 능력이 감소한다. 반대로 하중이 큰 바퀴는 더 큰 견인력을 발생시킬 수 있지만 구름 저항(Rolling Resistance), 타이어 변형(Tire Deformation), 구조 하중(Structural Loading)도 증가할 수 있다.

불균등한 하중 분포(Uneven Load Distribution)는 개별 바퀴가 서로 다른 슬립 조건(Slip Condition)을 경험하게 할 수 있다. 하중이 적은 구동 바퀴는 적용된 모터 토크에 비해 지면 반력(Ground Reaction)이 부족하기 때문에 과도하게 회전할 수 있다. 반면 하중이 큰 바퀴는 유효한 견인력 범위(Effective Traction Range)를 유지할 수 있다. 따라서 협조 토크 분배(Coordinated Torque Distribution)는 모든 바퀴에 동일한 구동 토크를 적용하기보다 추정 바퀴 하중, 바퀴 속도, 슬립 비율(Slip Ratio), 지형 특성을 고려해야 한다.

바퀴가 단차, 암석 또는 함몰부를 통과하면 접촉 형상(Contact Geometry)이 변화하고 이에 따라 수직력도 변한다. 장애물 등반(Obstacle Climbing) 중에는 선행 바퀴(Leading Wheel)가 일시적으로 하중의 상당 부분을 지지하고 다른 바퀴들은 지지 반력(Supporting Reaction)을 제공할 수 있다. 차량이 전진하면 중간 바퀴와 후륜이 장애물에 접촉하면서 하중 분포가 다시 변화한다. 최대 하중은 장애물 통과의 각 단계에서 서로 다른 바퀴에 발생할 수 있으므로 전체 통과 과정을 평가해야 한다.

연약 지형(Soft Terrain)에서는 바퀴 하중 재분배가 토양 변형(Soil Deformation) 및 침하(Sinkage)와 상호작용한다. 하중이 큰 바퀴는 모래나 진흙에 더 깊이 침투하여 토양 저항(Soil Resistance)을 증가시키고 유효 구름 형상(Effective Rolling Geometry)을 변화시킬 수 있다. 해당 바퀴 아래의 지지력이 감소하면 인접 바퀴로 추가적인 하중 이동이 발생할 수 있다. 이러한 상호작용은 침하 증가로 저항이 커지고, 추가적인 하중 재분배와 바퀴 슬립(Wheel Slip)이 발생하는 점진적인 이동 성능 저하를 유발할 수 있다.

구조 부품(Structural Component)은 불균일한 바퀴 하중에 의해 발생하는 변화된 힘을 견뎌야 한다. 차축(Axle), 서스펜션 암(Suspension Arm), 피벗(Pivot), 베어링(Bearing), 장착 브래킷(Mounting Bracket), 차체 연결부(Chassis Connection)는 수직, 종방향, 횡방향 하중이 다양하게 조합된 상태를 경험한다. 국부적인 하중 집중(Localized Load Concentration)은 피로 손상(Fatigue Damage)을 가속하거나 영구 변형(Permanent Deformation)을 발생시킬 수 있다. 따라서 기계 설계(Mechanical Design)는 동일한 정격 하중을 가정하는 데 의존하지 않고 예상되는 최대 바퀴 반력과 복합 하중 조건(Combined Loading Condition)을 고려해야 한다.

바퀴 하중 재분배는 차량 안정성과 전복 저항(Rollover Resistance)에도 영향을 미친다. 지지 다각형(Support Polygon)은 지지 바퀴의 유효 지면 접촉 위치(Effective Ground Contact Location)에 의해 정의된다. 수직력이 변화하면 일부 바퀴는 하중 감소 상태(Unloading Condition)에 접근하여 차량이 제공하는 유효 지지력이 감소할 수 있다. 무게중심 투영점(Center-of-Gravity Projection)이 남아 있는 지지 경계를 벗어나면 전복이 발생할 수 있다. 따라서 안정성 평가는 지형 형상, 서스펜션 관절 운동, 탑재 하중 위치, 동적 하중 이동을 포함해야 한다.

차량이 불규칙한 지형을 높은 속도로 통과할 때 동적 영향(Dynamic Effect)이 중요해진다. 바퀴 충격(Wheel Impact), 서스펜션 진동(Suspension Oscillation), 차체 관성(Chassis Inertia), 타이어 순응성(Tire Compliance)은 수직력의 일시적인 변화를 발생시킨다. 정적 구성에서는 충분한 하중이 유지되는 것으로 나타나더라도 바퀴가 순간적으로 유효 접촉을 상실할 수 있다. 서스펜션 감쇠(Suspension Damping)와 구조적 유연성(Structural Flexibility)은 이러한 힘 변화의 크기와 지속 시간에 영향을 미친다. 따라서 고속 이동 성능(High-Speed Mobility)을 확보하려면 정적 해석만이 아니라 동적 하중 해석(Dynamic Load Analysis)이 필요하다.

공학적 해석(Engineering Analysis)은 대표적인 차량 구성과 지형 조건에 대한 정적 평형 계산(Static Equilibrium Calculation)에서 시작해야 한다. 이러한 계산은 기준 바퀴 반력(Baseline Wheel Reaction)을 설정하고 무게중심 위치, 바퀴 간격, 서스펜션 형상의 영향을 식별한다. 이후 준정적 해석(Quasi-Static Analysis)을 통해 점진적인 장애물 통과와 관절 운동을 평가할 수 있다. 다물체 동역학 시뮬레이션(Multibody Dynamic Simulation)은 과도 하중(Transient Loading), 충격 응답(Impact Response), 서스펜션 운동과 바퀴-지면 접촉 사이의 상호작용을 분석하도록 해석 범위를 확장한다.

물리적 검증(Physical Validation)에서는 통제된 지형 조건에서 개별 바퀴의 수직력을 측정해야 한다. 로드셀(Load Cell), 계측형 서스펜션 부재(Instrumented Suspension Member), 변위 센서(Displacement Sensor), 차량 자세 측정(Vehicle Attitude Measurement)을 통해 실제 하중 재분배에 관한 정보를 확보할 수 있다. 시험에는 종방향 경사(Longitudinal Slope), 횡경사(Cross-Slope), 비대칭 장애물(Asymmetric Obstacle), 함몰부(Depression), 다양한 탑재 하중 구성을 포함해야 한다. 반복 측정(Repeated Measurement)은 예측 가능한 기계적 거동과 마찰, 지형 변형, 제조 공차로 인해 발생하는 변화를 구분하는 데 도움이 된다.

유용한 평가 체계(Evaluation Framework)는 정의된 통과 과정(Traversal Sequence) 전체에서 바퀴의 최대 및 최소 수직력, 하중 분포 비율(Load Distribution Ratio), 바퀴 하중 감소 지속 시간(Wheel Unloading Duration), 견인력 활용률(Traction Utilization)을 비교한다. 이러한 측정값은 서스펜션 구조가 하중을 효과적으로 분배하는지 또는 특정 바퀴에 과도한 하중 집중을 발생시키는지를 식별하는 데 도움이 된다. 또한 피벗 위치, 스프링 강성, 바퀴 간격, 탑재 하중 배치의 최적화에도 활용할 수 있다.

불규칙한 지형에서의 바퀴 하중 재분배(Wheel Load Redistribution on Uneven Terrain)는 궁극적으로 차량 형상(Vehicle Geometry), 질량 분포(Mass Distribution), 서스펜션 구조(Suspension Architecture), 지형 조건(Terrain Condition), 동적 운동(Dynamic Motion)의 상호작용에 의해 결정된다. 효과적인 공학 설계(Engineering Design)는 개별 바퀴가 추진과 지지를 위해 충분한 수직력을 유지하도록 보장하는 동시에 과도한 구조 하중과 불안정성을 방지해야 한다. 잘 설계된 다륜 플랫폼(Multiwheel Platform)은 반드시 모든 바퀴에 동일한 하중을 요구하지는 않지만, 목표 운용 지형 범위(Operating Terrain Envelope) 전체에서 제어 가능하고 유효한 하중 분포를 유지해야 한다.

## 09.07 Multiwheel Skid Steer and Turning Resistance

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

다륜 스키드 조향(Multiwheel Skid Steering)은 차체 양쪽에 위치한 바퀴의 상대 운동(Relative Motion)을 제어하여 회전을 발생시키는 차량 조향 방식(Vehicle Steering Method)이다. 전용 조향축(Steering Axis)을 중심으로 바퀴 방향을 변경하는 기존 조향 시스템과 달리, 스키드 조향 플랫폼(Skid-Steered Platform)은 좌우 바퀴의 속도 차이(Differential Wheel Velocity)와 타이어의 횡방향 슬립(Lateral Tire Slip)을 통해 진행 방향을 변경한다. 이러한 구조는 기계적 조향 장치를 단순화하지만, 특히 6륜 및 8륜 차량에서 상당한 회전 저항(Turning Resistance)을 발생시킨다.

스키드 조향 기동(Skid-Steer Maneuver) 중에는 좌우 바퀴가 차량의 종방향 축(Longitudinal Axis)과 거의 평행한 정렬 상태를 유지하면서 서로 다른 유효 궤적(Effective Trajectory)을 따라 움직인다. 이 과정에서 타이어-지면 접촉면(Tire-Ground Interface)에 발생하는 횡방향 운동은 구동계(Drivetrain)가 극복해야 하는 저항력(Resisting Force)을 생성한다. 이러한 힘은 차량 형상(Vehicle Geometry), 바퀴 하중(Wheel Loading), 타이어 특성(Tire Characteristics), 지형 특성(Terrain Properties), 순간 회전 반경(Instantaneous Turning Radius)에 따라 달라진다.

차동 구동(Differential Drive)과 다륜 스키드 조향(Multiwheel Skid Steering)의 차이를 이해하는 것은 중요하다. 일반적인 2륜 차동 구동 로봇(Two-Wheel Differential-Drive Robot)은 이상적인 조건에서 순수 구름 운동(Pure Rolling)을 근사적으로 구현할 수 있지만, 4륜 또는 6륜 스키드 조향 차량은 일반적으로 여러 접촉면(Contact Patch)에서 횡방향 미끄러짐(Lateral Slipping)이 필요하다. 이러한 차이는 추가적인 에너지 소산(Energy Dissipation), 타이어 마모(Tire Wear), 기계적 하중(Mechanical Loading)을 발생시키므로 구동계와 차체 설계에서 고려해야 한다.

종방향으로 떨어져 배치된 바퀴들이 조향 방향을 변경하지 않은 상태에서 곡선 궤적(Curved Trajectory)을 따라야 할 때 회전 저항(Turning Resistance)이 증가한다. 유효 회전 중심(Effective Turning Center)에서 멀리 위치한 바퀴는 일반적으로 더 큰 횡방향 속도 성분(Lateral Velocity Component)을 경험한다. 이로 인해 발생하는 타이어 스크럽(Tire Scrub)은 차량의 수직축(Vertical Axis)을 중심으로 저항 모멘트(Resisting Moment)를 생성한다. 따라서 긴 축간거리(Wheelbase)와 넓은 종방향 바퀴 간격(Longitudinal Wheel Spacing)은 회전을 어렵게 만들 수 있지만, 실제 관계는 접촉 조건과 하중 분포에 따라 달라진다.

윤거(Track Width)는 요 운동(Yaw Motion)을 발생시키는 데 사용할 수 있는 기계적 지레 효과(Mechanical Leverage)에 영향을 미친다. 윤거가 넓으면 좌우 종방향 바퀴 힘(Longitudinal Wheel Force)이 회전 모멘트(Turning Moment)를 생성하는 모멘트 암(Moment Arm)이 길어진다. 그러나 윤거는 개별 바퀴 궤적의 형상도 변화시키며 필요한 바퀴 속도에도 영향을 미칠 수 있다. 따라서 회전 성능(Turning Performance)은 축간거리, 윤거, 타이어-지면 힘(Tire-Ground Force), 사용 가능한 모터 토크(Available Motor Torque)의 복합적인 관계에 따라 결정된다.

바퀴 수(Wheel Count)가 증가하면 각 접촉 지점(Contact Point)이 전체 회전 저항에 기여하기 때문에 추가적인 복잡성이 발생한다. 6륜 차량은 4륜 차량보다 더 많은 타이어에 중량을 분산할 수 있지만, 추가된 접촉 지점은 횡방향 저항력(Lateral Resisting Force)도 생성할 수 있다. 8륜 플랫폼(Eight-Wheel Platform)은 특정 조건에서 더 큰 스크럽 저항(Scrub Resistance)을 경험할 수 있다. 그러나 개별 수직 하중(Normal Load)과 접촉 위치(Contact Location)도 중요하므로 바퀴 수만으로 회전 저항이 결정되지는 않는다.

각 바퀴에 작용하는 수직력(Normal Force)은 회전 저항에 대한 해당 바퀴의 기여도를 크게 좌우한다. 마찰이 높은 노면(High-Friction Surface)에서는 하중이 큰 바퀴가 미끄러지기 전에 상당한 횡방향 힘(Lateral Force)을 발생시킬 수 있다. 하중이 작은 바퀴는 일반적으로 횡방향 저항이 작지만 종방향 견인력(Longitudinal Traction)도 감소한다. 불규칙한 지형(Uneven Terrain)은 이러한 하중을 지속적으로 변화시키므로 관절형 다륜 차량(Articulated Multiwheel Vehicle)의 조향 응답은 서스펜션 구성(Suspension Configuration)과 국부적인 지면 접촉(Local Ground Contact)에 영향을 받는다.

타이어 폭(Tire Width)과 접촉면 형상(Contact Patch Geometry)은 횡방향 스크럽 거동(Lateral Scrub Behavior)에 영향을 미친다. 넓은 타이어는 확장된 접촉 영역(Contact Region)에 걸쳐 변형과 마찰력이 작용하기 때문에 저속 회전 중 더 큰 저항 모멘트(Resisting Moment)를 발생시킬 수 있다. 좁은 타이어는 일부 스크럽 효과를 줄일 수 있지만 연약 지형(Soft Terrain)에서는 충분한 부상 능력(Flotation)을 제공하지 못할 수 있다. 따라서 타이어 선정(Tire Selection)에서는 회전 효율(Turning Efficiency), 하중 용량(Load Capacity), 견인력, 접지 압력(Ground Pressure), 내구성(Durability)의 균형을 고려해야 한다.

타이어 구조(Tire Construction)도 스키드 조향 중 발생하는 힘에 영향을 미친다. 공기압 타이어(Pneumatic Tire)는 횡방향으로 변형되어 접촉 방향의 변화를 부분적으로 수용할 수 있지만, 솔리드 휠(Solid Wheel)은 더 큰 국부적인 힘을 차체에 전달하는 경우가 많다. 고무 강성(Rubber Stiffness), 트레드 패턴(Tread Pattern), 공기압(Inflation Pressure), 측벽 순응성(Sidewall Compliance)은 슬립의 시작과 진행에 영향을 미친다. 이러한 특성은 대표적인 수직 하중과 지형 조건에서 평가해야 한다.

강성 포장도로(Rigid Pavement)에서는 높은 마찰로 인해 상당한 회전 저항이 발생하고 타이어 마모가 가속될 수 있다. 저속 제자리 회전(Low-Speed Pivot Turn) 중에는 타이어 접촉면이 반복적인 횡방향 변형과 미끄러짐을 경험한다. 이에 따른 에너지 소산(Energy Dissipation)은 모터 전류(Motor Current)를 증가시키고 타이어와 구동계 부품에 상당한 열을 발생시킬 수 있다. 마모성이 높은 산업용 바닥(Industrial Surface)에서 반복적으로 운행하면 조향 관련 마모가 주요 유지보수 고려사항(Maintenance Consideration)이 될 수 있다.

자갈(Gravel), 모래(Sand), 느슨한 토양(Loose Soil)에서는 타이어-지면 마찰과 지형 변형(Terrain Deformation)을 통해 횡방향 저항이 발생한다. 스키드 조향은 토양을 측면으로 밀어내어 바퀴 자국(Rut)과 국부적인 토양 축적(Localized Material Accumulation)을 형성할 수 있다. 느슨한 지면에서는 바퀴가 더 쉽게 미끄러질 수 있지만, 토양 밀어내기 저항(Bulldozing Resistance)과 침하(Sinkage)가 필요한 회전 토크(Turning Torque)를 증가시킬 수 있다. 따라서 낮은 노면 마찰(Low Surface Friction)이 반드시 낮은 조향 에너지 소비(Steering Energy Consumption)를 의미하지는 않는다.

스키드 조향 플랫폼에서 바퀴 속도(Wheel Speed)와 차량 회전 반경(Turning Radius)의 관계는 이상적인 차동 구동 모델(Ideal Differential-Drive Model)보다 복잡하다. 종방향 슬립(Longitudinal Slip)과 타이어의 횡방향 운동(Lateral Tire Motion)으로 인해 유효 회전 반경(Effective Turning Radius)은 기하학적 예측값(Geometric Prediction)과 달라질 수 있다. 순간 회전 중심(Instantaneous Center of Rotation)은 지형 조건, 바퀴 하중, 명령 속도(Commanded Velocity)에 따라 이동할 수 있다. 정확한 운동 추정(Motion Estimation)을 위해서는 이러한 영향을 고려한 모델이 필요하다.

제자리 회전(Zero-Radius Turning)은 차량이 차체 내부의 한 지점을 중심으로 회전하기 때문에 특히 까다로운 운용 조건이다. 좌우 바퀴 그룹이 서로 반대 방향의 종방향 힘(Opposing Longitudinal Force)을 생성하는 동안 각 바퀴는 상당한 횡방향 운동을 수용해야 한다. 이 과정에서 발생하는 스크럽 하중(Scrub Load)은 큰 회전 반경을 가진 선회보다 훨씬 클 수 있다. 따라서 제자리 회전을 빈번하게 수행하는 차량에서는 모터 용량 산정(Motor Sizing), 열 해석(Thermal Analysis), 구조 검증(Structural Validation)에 이러한 조건을 포함해야 한다.

모터 토크 요구사항(Motor Torque Requirement)은 요 운동을 발생시키는 데 필요한 종방향 힘과 타이어의 횡방향 미끄러짐으로 인해 생성되는 저항을 모두 고려해야 한다. 단순화된 회전 모멘트 평형(Turning-Moment Balance)을 통해 필요한 차동 구동력(Differential Driving Effort)을 추정할 수 있지만, 현실적인 예측에는 바퀴별 접촉력(Wheel-Specific Contact Force)이 필요하다. 최대 토크 능력(Peak Torque Capability), 연속 토크 한계(Continuous Torque Limit), 감속기 효율(Gearbox Efficiency), 사용 가능한 견인력(Available Traction)이 함께 기동의 안정적인 수행 여부를 결정한다.

여러 구동 바퀴(Driven Wheel)에 대한 토크 분배(Torque Distribution)는 조향 효율(Steering Efficiency)에 영향을 미친다. 한쪽 바퀴 그룹 전체에 동일한 토크를 적용하는 방식은 각 바퀴의 수직 하중과 스크럽 조건이 다를 경우 비효율적일 수 있다. 개별 바퀴 제어(Individual Wheel Control)는 불필요한 슬립을 줄이고 기계적 응력(Mechanical Stress)을 더욱 효과적으로 분산할 수 있다. 그러나 최적 토크 할당(Optimal Torque Allocation)은 접촉력, 바퀴 속도, 목표 차량 운동(Desired Vehicle Motion)에 대한 신뢰할 수 있는 추정값에 의존한다.

서스펜션 관절 운동(Suspension Articulation)은 바퀴 위치와 수직 하중 분포를 변화시켜 스키드 조향 성능에 영향을 미친다. 로커-보기(Rocker-Bogie), 워킹 빔(Walking Beam), 독립 서스펜션(Independent Suspension) 시스템은 불규칙한 지형에서 회전할 때 서로 다른 접촉 패턴(Contact Pattern)을 형성한다. 부분적으로 하중이 감소한 바퀴는 횡방향 저항에 대한 기여도가 작아지지만 구동 견인력(Driving Traction)도 감소한다. 따라서 조향 거동은 서스펜션 운동학(Suspension Kinematics) 및 하중 재분배(Load Redistribution)와 함께 평가해야 한다.

바퀴의 종방향 배치(Longitudinal Wheel Placement)는 불필요한 회전 저항을 줄이도록 최적화할 수 있다. 일부 6륜 스키드 조향 차량에서는 중앙 바퀴 쌍(Middle Wheel Pair)을 약간 낮게 배치하거나 전후 바퀴의 하중을 줄이는 구성을 적용하여 회전 중 유효 접촉 축간거리(Effective Contact Wheelbase)를 단축할 수 있다. 이러한 설계는 기동성(Maneuverability)을 향상시킬 수 있지만 직진 안정성(Straight-Line Stability), 장애물 지지 능력(Obstacle Support), 하중 분담(Load Sharing)을 저하시킬 수 있다. 이러한 상충관계(Tradeoff)는 적용 목적에 따라 평가해야 한다.

회전 저항(Turning Resistance)은 에너지 효율(Energy Efficiency)과 임무 지속 시간(Mission Endurance)에도 영향을 미친다. 스키드 조향 중 소비되는 전력(Electrical Power)에는 유효한 차량 운동에 사용되는 에너지와 타이어 미끄러짐, 토양 변형, 구동계 마찰(Drivetrain Friction), 모터 발열(Motor Heating)에 따른 손실이 포함된다. 반복적인 급회전(Tight Turn)은 비슷한 거리의 직진 주행보다 훨씬 많은 에너지를 소비할 수 있다. 경로 계획(Route Planning)은 운용 공간이 허용하는 경우 더 완만한 곡률(Smoother Curvature)을 선택하여 이러한 손실을 줄일 수 있다.

기계적 내구성(Mechanical Durability)은 다륜 스키드 조향에서 고려해야 할 또 다른 중요한 요소이다. 횡방향 접촉력(Lateral Contact Force)은 바퀴 축(Wheel Shaft), 베어링(Bearing), 서스펜션 암(Suspension Arm), 차체 장착 구조(Chassis Mounting Structure)에 추가적인 굽힘 모멘트(Bending Moment)를 발생시킨다. 반복적인 제자리 회전(Pivot Turn)은 피로 하중(Fatigue Loading)을 발생시키고 관절부 마모(Joint Wear)를 가속할 수 있다. 따라서 부품 선정(Component Selection)에서는 직진 주행 하중만을 기준으로 하지 않고 수직, 종방향, 횡방향 힘이 결합된 복합 하중(Combined Load)을 고려해야 한다.

제어 전략(Control Strategy)은 지형 마찰(Terrain Friction)과 바퀴 슬립(Wheel Slip)의 불확실성(Uncertainty)을 고려해야 한다. 스키드 조향 중에는 바퀴 엔코더 측정값(Wheel Encoder Measurement)만으로 차량 변위(Vehicle Displacement)를 정확하게 표현하지 못할 수 있다. 관성 측정(Inertial Measurement), 시각 주행거리 추정(Visual Odometry), 라이다 기반 위치 추정(LiDAR-Based Localization), 추정 접촉력(Estimated Contact Force)은 운동 추정(Motion Estimation)의 정확도를 높일 수 있다. 이후 피드백 제어(Feedback Control)는 차동 바퀴 속도나 토크 명령(Torque Command)을 조정하여 방향 오차(Heading Error)와 과도한 슬립을 줄일 수 있다.

공학적 시뮬레이션(Engineering Simulation)은 차량 운동학(Vehicle Kinematics), 바퀴-지면 접촉 역학(Wheel-Ground Contact Mechanics), 구동계 동역학(Drivetrain Dynamics)을 결합해야 한다. 단순화된 모델(Simplified Model)은 회전 반경과 요 토크(Yaw Torque)의 초기 추정값을 제공하며, 다물체 시뮬레이션(Multibody Simulation)은 개별 바퀴 하중과 횡방향 접촉력을 표현할 수 있다. 모래나 토양에서는 변형 가능한 지형 모델(Deformable-Terrain Model)이 필요할 수 있다. 모델 매개변수(Model Parameter)는 이상적인 구름 운동을 가정하기보다 물리적 측정값을 이용해 보정해야 한다.

물리적 검증(Physical Validation)에는 대표적인 노면에서 직진 주행(Straight Driving), 일정 반경 회전(Constant-Radius Turning), 제자리 회전(Zero-Radius Rotation), 반복 조향 시험(Repeated Steering Cycle)을 포함해야 한다. 모터 전류, 바퀴 속도, 요 각속도(Yaw Rate), 회전 반경, 타이어 온도(Tire Temperature), 에너지 소비(Energy Consumption)를 측정하면 중요한 성능 차이를 확인할 수 있다. 또한 탑재 하중(Payload), 타이어 공기압(Tire Pressure), 지형 조건(Terrain Condition), 서스펜션 관절 운동을 변화시키며 시험하여 최악 조건의 조향 저항(Worst-Case Steering Resistance)을 식별해야 한다.

다륜 스키드 조향(Multiwheel Skid Steering)은 4륜, 6륜, 8륜 로봇 차량을 제어하는 기계적으로 단순한 방법을 제공하지만, 그 성능은 타이어-지면 상호작용(Tire-Ground Interaction)과 차량 형상(Vehicle Geometry)에 의해 크게 제한된다. 성공적인 공학 설계(Engineering Design)를 위해서는 바퀴 간격(Wheel Spacing), 윤거(Track Width), 하중 분포(Load Distribution), 타이어 특성(Tire Properties), 모터 토크(Motor Torque), 서스펜션 거동(Suspension Behavior), 조향 제어(Steering Control)를 통합적으로 최적화해야 한다. 궁극적인 목표는 과도한 에너지 손실(Energy Loss), 타이어 마모(Tire Wear), 구조 하중(Structural Loading)을 발생시키지 않으면서 신뢰할 수 있는 기동성(Reliable Maneuverability)을 확보하는 것이다.

## 09.08 Four Six Eight Wheel Architecture Tradeoffs

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

4륜, 6륜, 8륜 구조(Four-Wheel, Six-Wheel, and Eight-Wheel Architectures)는 이동 성능(Mobility), 탑재 하중 용량(Payload Capacity), 안정성(Stability), 기계적 복잡성(Mechanical Complexity) 사이의 균형을 확보하기 위한 서로 다른 공학적 접근 방식(Engineering Approach)을 나타낸다. 바퀴 수를 증가시키면 차량 중량을 더 많은 접촉 지점(Contact Point)에 분산하고 불규칙한 지형에서 지지 능력을 향상시킬 수 있다. 그러나 추가적인 바퀴는 구동계 손실(Drivetrain Loss), 조향 저항(Steering Resistance), 구조 질량(Structural Mass), 유지보수 요구사항(Maintenance Requirement)도 증가시킨다. 따라서 구조 선정(Architecture Selection)은 단순한 바퀴 수가 아니라 목표 운용 환경(Intended Operating Environment)을 반영해야 한다.

4륜 플랫폼(Four-Wheel Platform)은 상대적으로 단순한 기계적 배치(Mechanical Layout)를 제공하며 모터(Motor), 베어링(Bearing), 서스펜션 링크(Suspension Link), 전기 연결부(Electrical Connection)의 수가 적다. 소형 차체(Compact Chassis)는 제한된 공간(Confined Space)에서 기동성(Maneuverability)을 높이고 제조 비용(Manufacturing Cost)을 줄이는 데 유리하다. 그러나 4륜 차량은 장애물이나 불규칙한 지면을 통과할 때 상당한 하중 이동(Load Transfer)을 경험할 수 있다. 안정적인 접촉을 유지하려면 서스펜션 순응성(Suspension Compliance), 차축 관절 운동(Axle Articulation), 신중한 차체 형상 설계(Chassis Geometry Design)가 필요한 경우가 많다.

6륜 구조(Six-Wheel Architecture)는 기계적 단순성(Mechanical Simplicity)과 지형 적응성(Terrain Adaptability) 사이의 중간적인 해결책을 제공한다. 추가적인 바퀴 접촉(Wheel Contact)은 하중 분담(Load Sharing)을 개선하고 연속된 지지 지점(Support Point) 사이의 거리를 줄일 수 있다. 6륜 플랫폼은 한 바퀴가 함몰부(Depression)나 장애물(Obstacle)에 진입하더라도 유효한 견인력(Traction)을 유지할 수 있다. 그러나 강체 구조(Rigid Configuration)에서는 여전히 바퀴 하중 감소(Wheel Unloading)가 발생할 수 있으므로 이러한 이점은 서스펜션 형상(Suspension Geometry)과 접촉 연속성(Contact Continuity)에 따라 달라진다.

8륜 플랫폼(Eight-Wheel Platform)은 사용 가능한 지지 지점(Support Point)을 확대하며 더 큰 탑재 하중이나 긴 차체를 수용할 수 있다. 추가 차축(Additional Axle)은 더 넓은 종방향 거리(Longitudinal Distance)에 걸쳐 하중을 분산하고 특정 장애물 통과 조건(Obstacle-Crossing Condition)에서 지지 능력을 향상시킬 수 있다. 그러나 바퀴 수가 증가한다고 반드시 우수한 이동 성능이 보장되는 것은 아니다. 부적절하게 설계된 서스펜션 시스템(Suspension System)은 불균등한 바퀴 하중(Uneven Wheel Loading), 과도한 구조적 구속(Structural Constraint), 상당한 회전 저항(Turning Resistance)을 발생시킬 수 있다.

바퀴 하중 분포(Wheel Load Distribution)는 이러한 구조를 비교할 때 핵심적으로 고려해야 하는 요소이다. 이상화된 조건(Idealized Condition)에서는 차량 질량이 일정하고 하중이 효과적으로 분담된다는 전제하에 바퀴 수가 증가하면 바퀴당 평균 정적 하중(Average Static Load)이 감소한다. 실제로는 지형 높이 차이(Terrain Elevation Difference), 탑재 하중 배치(Payload Placement), 서스펜션 강성(Suspension Stiffness)이 불균등한 반력(Unequal Reaction Force)을 발생시킨다. 따라서 개별 바퀴의 최대 하중(Maximum Individual Wheel Load)은 명목상 평균 하중(Nominal Average Load)보다 상당히 클 수 있다.

지면 접촉 연속성(Ground Contact Continuity)은 각 구조가 국부적인 지형 변화(Local Terrain Variation)를 얼마나 효과적으로 수용하는지에 따라 결정된다. 4륜 차량은 일반적으로 대각선 방향 장애물(Diagonal Obstacle)을 통과할 때 접촉을 유지하기 위해 충분한 서스펜션 이동 거리(Suspension Travel)가 필요하다. 6륜 플랫폼은 로커-보기(Rocker-Bogie), 워킹 빔(Walking Beam), 독립 서스펜션(Independent Suspension) 구조를 이용하여 여러 접촉 지점을 조정할 수 있다. 8륜 시스템은 추가적인 중복성(Redundancy)을 제공할 수 있지만, 구속 조건이 더 많기 때문에 서스펜션 관절 운동(Suspension Articulation)이 특히 중요하다.

장애물 등반 성능(Obstacle Climbing Performance)은 바퀴 직경(Wheel Diameter), 사용 가능한 토크(Available Torque), 접촉 형상(Contact Geometry), 지지 바퀴의 순차적인 접촉 과정(Sequence of Supporting Wheels)에 따라 결정된다. 4륜 플랫폼은 전륜 차축(Front Axle)이 단차(Step)에 접촉할 때 상당한 차체 피치(Chassis Pitch)를 경험할 수 있다. 6륜 및 8륜 구조는 등반 과정에서 중간 지지(Intermediate Support)를 제공하여 급격한 차체 운동(Body Motion)을 줄일 가능성이 있다. 그러나 바퀴 간격(Wheel Spacing)과 관절 구조(Articulation)가 적절하지 않으면 추가 바퀴가 간섭(Interference)이나 불리한 하중 이동(Unfavorable Load Transfer)을 발생시킬 수도 있다.

축간거리(Wheelbase)와 바퀴 간격(Wheel Spacing)은 구조적 성능에 큰 영향을 미친다. 축간거리가 짧은 4륜 플랫폼은 일반적으로 작은 회전 공간(Turning Envelope)과 유리한 배면 통과 형상(Breakover Geometry)을 제공한다. 차체가 긴 6륜 및 8륜 차량은 더 큰 구조물에 탑재 하중을 분산할 수 있지만 볼록한 지형(Convex Terrain)에서 차체 하부가 지면에 접촉하는 현상(Grounding)에 더 취약할 수 있다. 안정성, 장애물 통과 능력(Obstacle Negotiation), 차량 내부 배치(Vehicle Packaging)의 균형을 확보하려면 적절한 차축 간격(Axle Spacing), 지상고(Ground Clearance), 서스펜션 이동 거리가 필요하다.

스키드 조향 저항(Skid-Steering Resistance)은 종방향으로 떨어진 바퀴 접촉 지점이 추가로 회전에 참여할수록 일반적으로 더 까다로운 문제가 된다. 4륜 차량에서도 상당한 타이어 스크럽(Tire Scrub)이 발생할 수 있으며, 6륜 및 8륜 플랫폼은 유사한 조건에서 더 큰 횡방향 저항(Lateral Resistance)을 생성할 수 있다. 실제 저항은 수직 하중 분포(Normal Load Distribution), 타이어 특성(Tire Properties), 바퀴 간격, 노면 마찰(Surface Friction)에 따라 달라진다. 바퀴 수가 증가한다고 저항이 반드시 비례하여 증가하는 것은 아니다.

구동계 구성(Drivetrain Configuration)은 견인력과 시스템 복잡성(System Complexity) 사이에 추가적인 상충관계(Tradeoff)를 형성한다. 4륜 플랫폼은 2륜 구동(Two-Wheel Drive) 또는 4륜 구동(Four-Wheel Drive)을 사용할 수 있으며, 6륜 및 8륜 시스템은 구동 바퀴(Driven Wheel)와 비구동 바퀴(Passive Wheel)의 다양한 조합을 지원한다. 구동 바퀴 수를 늘리면 사용 가능한 견인력을 향상시킬 수 있지만 추가적인 모터, 동력 전달 장치(Transmission), 배선(Wiring), 제어 협조(Control Coordination)가 필요하다. 부분 구동 구성(Partial-Drive Configuration)은 복잡성을 줄이지만 하중이 큰 바퀴에 구동 토크가 전달되지 않으면 추진 능력이 제한될 수 있다.

모터 용량 산정(Motor Sizing)은 최대 바퀴 하중(Peak Wheel Load), 장애물에 의한 힘(Obstacle Force), 조향 저항, 목표 운전 주기(Intended Duty Cycle)를 고려해야 한다. 추진력을 더 많은 구동 바퀴에 분산하면 유리한 조건에서 개별 모터의 명목 토크 요구량(Nominal Torque Demand)을 줄일 수 있다. 그러나 불균등한 접촉력(Unequal Contact Force)은 추진력 요구사항을 일부 바퀴에 집중시킬 수 있다. 따라서 모터 선정(Motor Selection)은 이상적인 균등 하중 가정이 아니라 최악 조건의 견인력(Worst-Case Traction)과 하중 이동 시나리오(Load-Transfer Scenario)를 기준으로 수행해야 한다.

에너지 효율(Energy Efficiency)은 구름 저항(Rolling Resistance), 구동계 손실(Drivetrain Loss), 조향 거동(Steering Behavior), 차량 질량(Vehicle Mass)의 영향을 받는다. 추가적인 바퀴는 회전 부품(Rotating Component)을 증가시키고 기계적 마찰(Mechanical Friction)을 높일 가능성이 있다. 연약 지형(Soft Terrain)에서는 개선된 하중 분포가 침하(Sinkage)를 줄여 이러한 손실의 일부를 상쇄할 수 있다. 반면 강성 노면(Rigid Surface)에서는 타이어 스크럽 증가와 구동계 복잡성으로 인해 효율이 감소할 수 있다. 따라서 선호되는 구조는 지형 구성(Terrain Composition)과 임무 특성(Mission Characteristic)에 따라 달라진다.

차량 안정성(Vehicle Stability)은 윤거(Track Width), 무게중심 위치(Center-of-Gravity Position), 서스펜션 형상(Suspension Geometry), 유효 지면 지지(Effective Ground Support)에 따라 결정된다. 추가 차축(Additional Axle)은 종방향 지지 영역(Longitudinal Support Region)을 확장하여 특정 피칭 조건(Pitching Condition)에 대한 저항을 향상시킬 수 있다. 그러나 바퀴 수를 늘린다고 횡방향 전복 저항(Lateral Rollover Resistance)이 자동으로 개선되지는 않는다. 무게중심이 높거나 윤거가 좁으면 4륜, 6륜, 8륜 여부와 관계없이 안정성 문제가 발생할 수 있다.

바퀴 수와 차체 길이가 증가하면 구조 공학(Structural Engineering)의 요구사항도 더욱 까다로워진다. 6륜 및 8륜 차량은 프레임 굽힘(Frame Bending), 비틀림 강성(Torsional Stiffness), 차축 정렬(Axle Alignment), 서스펜션 장착 하중(Suspension Mounting Load)을 신중하게 고려해야 한다. 추가적인 바퀴 어셈블리(Wheel Assembly)는 수직력을 분산할 수 있지만 구조적 연결부(Structural Interface)와 피로에 민감한 부품(Fatigue-Sensitive Component)도 증가시킨다. 관절형 구조(Articulated Structure)는 지형에 의한 비틀림(Terrain-Induced Twisting)을 줄일 수 있지만 관절(Joint)과 베어링에 대한 요구사항을 증가시킨다.

신뢰성(Reliability)과 유지보수성(Maintainability)은 중요한 운용상의 차이를 발생시킨다. 4륜 플랫폼은 일반적으로 부품 수가 적어 점검(Inspection), 교체(Replacement), 고장 진단(Troubleshooting) 절차가 단순하다. 6륜 시스템은 부품 수가 증가하지만 유용한 이동 중복성(Mobility Redundancy)을 제공할 수 있다. 8륜 구조는 추가적인 지지 지점을 제공하지만 모터, 베어링, 타이어, 서스펜션 관절의 수가 증가하여 유지보수 부담(Maintenance Exposure)과 잠재적인 고장 위치(Potential Failure Location)도 늘어난다.

고장 허용 능력(Fault Tolerance)은 실제 구동계와 서스펜션 설계에 따라 평가해야 한다. 6륜 또는 8륜 차량은 개별 바퀴 구동 장치(Individual Wheel Drive)가 고장 나더라도 다른 바퀴에서 충분한 견인력을 확보할 수 있다면 계속 이동할 수 있다. 그러나 바퀴 고착(Seized Wheel), 서스펜션 관절 손상(Damaged Suspension Joint), 동력 전달 장치 고장(Failed Transmission)은 상당한 저항을 발생시킬 수 있다. 따라서 중복성(Redundancy)은 기계적 격리(Mechanical Isolation), 제어 능력(Control Capability), 하중 분포, 특정 고장 형태(Failure Mode)의 결과에 따라 결정된다.

탑재 하중 용량(Payload Capacity)은 더 큰 다륜 구조(Multiwheel Architecture)를 선택하는 주요 이유 중 하나이다. 추가 바퀴는 명목 접촉 압력(Nominal Contact Pressure)을 낮추고 구조 하중(Structural Load)을 더 많은 차축에 분산할 수 있다. 그러나 탑재 하중 용량은 여전히 타이어 정격(Tire Rating), 차축 강도(Axle Strength), 차체 강성(Chassis Stiffness), 모터 능력(Motor Capability), 제동 성능(Braking Performance), 안정성 여유(Stability Margin)에 의해 제한된다. 이러한 제약을 해결하지 않고 바퀴 수만 증가시키면 허용 탑재 하중(Allowable Payload)이 실질적으로 거의 개선되지 않을 수 있다.

제조 비용(Manufacturing Cost)과 통합 작업(Integration Effort)은 일반적으로 구조적 복잡성이 증가할수록 커진다. 4륜 시스템은 기계적 어셈블리(Mechanical Assembly)가 적고 전기적 통합(Electrical Integration)이 단순하다. 6륜 구성은 추가 부품과 서스펜션 협조(Suspension Coordination) 요구사항을 도입한다. 8륜 플랫폼은 더 광범위한 구조물 제작(Structural Fabrication), 구동계 동기화(Drivetrain Synchronization), 유지보수 접근성(Maintenance Access)이 필요할 수 있다. 수명주기 비용(Lifecycle Cost)에는 공학적 개발 노력(Engineering Effort), 부품 교체(Component Replacement), 에너지 소비(Energy Consumption), 운용 중단 시간(Operational Downtime)을 포함해야 한다.

구조 비교(Architecture Comparison)는 개별적인 기하학적 지표(Geometric Indicator)가 아니라 대표적인 지형 및 임무 시나리오(Representative Terrain and Mission Scenario)를 기반으로 수행해야 한다. 관련 평가 항목에는 장애물 등반(Obstacle Climbing), 간극 통과(Gap Crossing), 횡경사 안정성(Cross-Slope Stability), 연약 지반 견인력(Soft-Ground Traction), 회전 저항(Turning Resistance), 에너지 소비가 포함된다. 시험에서는 탑재 하중 변화(Payload Variation), 바퀴 하중 감소(Wheel Unloading), 서스펜션 이동 거리(Suspension Travel), 부품 온도(Component Temperature)도 고려해야 한다. 4륜, 6륜, 8륜 설계 사이의 의미 있는 차이를 확인하려면 일관된 운용 조건(Consistent Operating Condition)이 필요하다.

실용적인 선정 절차(Practical Selection Process)는 지형 난이도(Terrain Severity), 탑재 하중 요구사항(Payload Requirement), 차량 치수(Vehicle Dimension), 회전 제약 조건(Turning Constraint), 허용 가능한 시스템 복잡성을 정의하는 것에서 시작한다. 4륜 구조는 소형 플랫폼(Compact Platform)과 중간 수준의 지형 조건(Moderate Terrain)에 적합한 경우가 많다. 6륜 시스템은 향상된 접촉 연속성(Contact Continuity)과 장애물 지지 능력(Obstacle Support)이 필요한 경우 유용한 절충안(Compromise)을 제공한다. 8륜 플랫폼은 탑재 하중 분산(Payload Distribution), 차체 길이(Chassis Length), 특수 지형 요구사항(Specialized Terrain Requirement)이 추가적인 복잡성을 정당화할 때 매력적인 선택지가 된다.

최종 구조 결정(Final Architecture Decision)은 바퀴 수를 독립적인 성능 변수(Independent Performance Variable)로 취급하기보다 전체 이동 시스템(Complete Mobility System)을 고려해야 한다. 바퀴 직경(Wheel Diameter), 타이어 폭(Tire Width), 서스펜션 관절 운동(Suspension Articulation), 모터 토크(Motor Torque), 차체 형상(Chassis Geometry), 제어 전략(Control Strategy)은 각 구성이 얼마나 효과적으로 작동하는지를 결정한다. 잘 설계된 4륜 차량은 특정 조건에서 부적절하게 설계된 8륜 플랫폼보다 우수한 성능을 보일 수 있다. 반대로 적절한 관절 구조를 갖춘 다륜 시스템(Articulated Multiwheel System)은 까다로운 환경에서 상당한 이점을 제공할 수 있다.

4륜, 6륜, 8륜 구조는 궁극적으로 통합 기계 해석(Integrated Mechanical Analysis), 시뮬레이션(Simulation), 물리적 시험(Physical Testing)을 통해 평가해야 한다. 목표는 바퀴 수를 최대화하는 것이 아니라 신뢰할 수 있는 견인력(Reliable Traction), 안정적인 지지(Stable Support), 관리 가능한 조향 저항(Manageable Steering Resistance), 허용 가능한 에너지 효율(Acceptable Energy Efficiency), 충분한 구조 내구성(Structural Durability)을 확보하는 것이다. 선호되는 구성(Preferred Configuration)은 가장 낮은 수준의 실용적인 시스템 복잡성(System Complexity)과 수명주기 부담(Lifecycle Burden)으로 요구되는 이동 성능 범위(Mobility Performance Envelope)를 충족하는 구조이다.
